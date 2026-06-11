# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-type.h

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-type.h`
- Purpose: packed image geometry/control structs shared with firmware or binary interfaces.
- Important symbols: global limits like `IMG_MAX_HW_INPUTS/OUTPUTS/PLANES/COMPONENTS`; packed structs `img_crop`, `img_region`, `img_offset`, `img_mux`, and `img_mmsys_ctrl`.
- Dependencies/integration: pure type header on top of `<linux/types.h>`; likely part of the ABI carried through `mtk-img-ipi.h` and CMDQ/MMSYS configuration.
- Risks/study notes: `__packed` indicates layout sensitivity across host/firmware boundaries; changing field order or widths would be ABI-breaking.
