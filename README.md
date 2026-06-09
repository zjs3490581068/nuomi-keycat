# 糯米键盘猫

`nuomi-keycat` 是一只 Codex 兼容的自定义桌面宠物：粉色与奶白配色、毛绒贴纸风、圆圆的小身体、小黑豆眼、粉色耳尖、蓬松尾巴，并抱着一个没有文字和 logo 的极简小键盘。

它的性格设定是聪明、温和、有点认真，像一个安静陪你工作的 Codex 小伙伴。

## 预览

### 完整状态联系图

![糯米键盘猫状态联系图](assets/contact-sheet.png)

### 常用动画

| 待机 | 右移 | 左移 |
| --- | --- | --- |
| ![idle](assets/previews/idle.gif) | ![running-right](assets/previews/running-right.gif) | ![running-left](assets/previews/running-left.gif) |

| 挥手 | 跳跃 | 失败 |
| --- | --- | --- |
| ![waving](assets/previews/waving.gif) | ![jumping](assets/previews/jumping.gif) | ![failed](assets/previews/failed.gif) |

| 等待 | 运行中 | 审阅 |
| --- | --- | --- |
| ![waiting](assets/previews/waiting.gif) | ![running](assets/previews/running.gif) | ![review](assets/previews/review.gif) |

## 文件结构

```text
.
├── README.md
├── pet.json
├── spritesheet.webp
└── assets
    ├── contact-sheet.png
    └── previews
        ├── idle.gif
        ├── running-right.gif
        ├── running-left.gif
        ├── waving.gif
        ├── jumping.gif
        ├── failed.gif
        ├── waiting.gif
        ├── running.gif
        └── review.gif
```

## 安装到 Codex

把本文件夹中的 `pet.json` 和 `spritesheet.webp` 放到 Codex pets 目录即可：

```bash
mkdir -p ~/.codex/pets/nuomi-keycat
cp pet.json ~/.codex/pets/nuomi-keycat/pet.json
cp spritesheet.webp ~/.codex/pets/nuomi-keycat/spritesheet.webp
```

安装后的目录应该是：

```text
~/.codex/pets/nuomi-keycat/
├── pet.json
└── spritesheet.webp
```

## 宠物信息

```json
{
  "id": "nuomi-keycat",
  "displayName": "糯米键盘猫",
  "description": "一只粉色与奶白配色的毛绒贴纸风小猫，抱着极简小键盘，安静陪用户工作的 Codex 小伙伴。",
  "spritesheetPath": "spritesheet.webp"
}
```

## 动画状态

这个 spritesheet 覆盖 Codex 宠物需要的 9 个状态：

- `idle`：安静待机，轻微呼吸和眨眼。
- `running-right`：向右移动。
- `running-left`：向左移动。
- `waving`：挥手打招呼。
- `jumping`：轻轻跳起。
- `failed`：轻微沮丧，但不夸张。
- `waiting`：等待用户输入或批准。
- `running`：专注运行任务、敲键盘或思考。
- `review`：认真审阅输出。

