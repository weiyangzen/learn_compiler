# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_regs.h`
- Purpose: prototypes for the legacy VPU-shared-structure population helpers.
- Important symbols: `mtk_mdp_hw_set_input_addr()`, `mtk_mdp_hw_set_output_addr()`, size/format/rotation/alpha setters.
- Dependencies: core types.
- Integration role: internal contract used by the mem2mem worker.
- Risks: none beyond the implicit coupling with firmware struct layout.
- Study notes: naming stays “hw_set” even though the destination is VPU shared memory.
