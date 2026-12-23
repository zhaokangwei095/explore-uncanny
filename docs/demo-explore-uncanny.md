# explore-uncanny · 废弃气象站实跑记录

## 结论

- 完整 14 帧故事线、分镜、`scenes.json`、提示词包已按 skill 流水线落盘。
- 实际生成 3 帧：封面 00、定价帧 10、病房结尾 13；内容图已由 skill 脚本叠中文字幕，封面已单独生成。
- 主代表图：`/tmp/skill-runs/visual/explore-uncanny/representative.jpg`（封面，1024×1436 JPEG，285KB）。
- 1200×1200 三帧联系表：`/tmp/skill-runs/visual/explore-uncanny/contact-sheet.jpg`。
- `validate.mjs`：0 error / 1 warning（帧 12 仅 1 条 R 规则），退出码 2。
- 全部图片为 **AI 生成示意**；故事纯属虚构；未访问真实账号、未发布。

## 读取的 skill 文件

- `SKILL.md`
- `references/01_方法论骨架.md`
- `references/02_视觉语言.md`（R 规则、机位）
- `references/03_场景模块库.md`
- `references/06_验收清单.md`
- `references/07_输出目录规范.md`
- `references/15_标题风格.md`
- `examples/demo_scenes.json`
- `scripts/gen_pack.mjs`、`scripts/check_title.py`、`scripts/burn_subtitles.py`、`scripts/make_cover.py`、`scripts/validate.mjs`

## 实际命令 / 步骤

1. 标题校验：
   ```bash
   python3 /tmp/skill-showcase/skills/explore-uncanny/scripts/check_title.py \
     "山上的耳朵" "废弃气象站停用十年后，值班记录每天还在更新"
   ```
   结果：`error 0 条`；短标题 A 流派 5 字，长标题 B 流派 21 字通过。

2. 写完整故事线与分镜：`01_选题卡.md`、`02_故事线.md`、`03_分镜表.md`、`scenes.json`（14 帧，hero_frame=10）。

3. 用 skill 脚本装配提示词：
   ```bash
   node /tmp/skill-showcase/skills/explore-uncanny/scripts/gen_pack.mjs \
     "/tmp/skill-runs/visual/explore-uncanny/废弃气象站"
   ```
   结果：`✓ 生成 14 帧`；`结构与禁用词检查通过`；`COMPO_DOWN 2 帧｜尺寸句缺失 0 帧`；退出码 0。

4. 用 Magpie `workbuddy/hunyuan-image-alpha` 生图，完整 `prompt_en` 原样传入：
   - hero 10：请求 `n=4`，工具实际返回 1 张 → `out/10_hero.png`
   - 封面 00 → `out/00_cover.png`
   - 病房 13 → `out/13_ward.png`
   - 逐条记录见 `generation-log.md`。

5. 叠字幕、做封面、验收：
   ```bash
   python3 /tmp/skill-showcase/skills/explore-uncanny/scripts/burn_subtitles.py .
   python3 /tmp/skill-showcase/skills/explore-uncanny/scripts/make_cover.py .
   node /tmp/skill-showcase/skills/explore-uncanny/scripts/validate.mjs .
   ```
   结果：字幕已叠 2 张；封面已生成；验收 0 error / 1 warning，退出码 2。

6. 裁掉 Hunyuan 底边 100px 工具水印，转 JPEG（1024×1436，<2MB），Pillow 合成 1200×1200 联系表。

## 实际生成产物 vs 中间产物

- **实际生成底图**：`out/00_cover.png`、`out/10_hero.png`、`out/13_ward.png`。
- **实际带字幕/封面成图**：`out/subtitled/00_封面.png`、`out/subtitled/10_hero.png`、`out/subtitled/13_ward.png`。
- **最终 JPEG**：上述三图的 `.jpg` 版本 + `representative.jpg` + `contact-sheet.jpg`。
- **完整但未出图的帧**：01–04、06–09、11–12（共 11 帧）；其分镜与 prompt 完整存在，不冒充已出图。

## 限制

- 14 帧完整故事仅实际出图 3 帧，不是 14 张完整成图。
- hero 请求四张，工具只返回一张；俯视深井帧 08 未出图。
- 画幅为 1024×1536（2:3），不是严格 9:16。
- 生成图底部有工具水印，最终 JPEG 裁掉底边 100px；原始 PNG 保留。
- 结尾 B 超画面是 AI 对物证的示意，不是医学影像，也不指认任何真实机构。

## 主 README 中文caption（ factual ）

> 探险脑洞图文生成器：以「废弃气象站」为题跑出 14 帧完整故事线与提示词，并实际生成封面、定价帧和病房结尾 3 帧，中文字幕与封面均由 skill 脚本后期叠加；AI 生成示意，故事纯属虚构。
