# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-comp.c`
- Purpose: MDP3 component discovery, clock/PM management, per-component command-queue ops, and context binding from generic config records to concrete hardware blocks.
- Important symbols: large `mdp_comp_ops` implementations for RDMA/RSZ/WROT/WDMA/TDSHP/COLOR/CCORR/AAL/HDR/FG/OVL/PAD; discovery helpers `mdp_comp_config()`, `mdp_comp_create()`, `mdp_comp_ctx_config()`; clock helpers `mdp_comp_clock_on/off()` and batched variants.
- Dependencies: SoC config tables, core/regs headers, MMIO register headers, PM runtime, OF/CMDQ register lookup, and many `MM_REG_*` macros from elsewhere.
- Integration role: this is the hardware-programming heart of MDP3; CMDQ code delegates almost all per-block frame/subframe programming to these ops.
- Risks: pervasive platform branches via global `p_id`; some blocks are only meaningfully implemented for one layout family; companion blend/merge/clock logic is table-driven and easy to misconfigure; many magic masks/bits are embedded directly in the ops.
- Study notes: `mdp_comp_ctx_config()` is the key binder from generic `img_compparam` entries to live `mdp_comp` objects plus input/output frame references, and `get_comp_flag()` exposes shared-resource semantics such as RDMA0/RSZ1 SRAM sharing.
