# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-img-ipi.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-img-ipi.h`
- Purpose: generic image-processing IPI/frameparam ABI and platform-discriminated config access macros for MDP3.
- Important symbols: top-level frame message structs (`img_ipi_frameparam`, `img_ipi_param`), buffer/format structs, control flags, platform ids, and the `CFG_*` macros that abstract `8183` vs `8195` union layout access.
- Dependencies: includes both shared-memory schema headers and `mtk-mdp3-type.h`.
- Integration role: common ABI layer used by config generation, command queue code, and component programming.
- Risks: `#define MT8188 8195` intentionally aliases MT8188 to the 8195 layout, which is subtle and important; all access macros depend on correct platform id and non-error pointers.
- Study notes: the macros are central to the whole codebase; almost every platform-conditional access flows through `CFG_GET`, `CFG_ADDR`, or `CFG_COMP`.
