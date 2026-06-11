# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cfg_regs.h`
- Auto-generated register offset map for `TPC0_CFG`.
- Important layout: `KERNEL_TENSOR_0..7` register windows occupy the first large region; kernel launch metadata and `SRF_0..31` follow; runtime control/status registers sit around `0xE067FC`-`0xE06860`; a second near-identical `QM_TENSOR_0..7` and QM launch/SRF region starts at `0xE06A00`; MBIST registers end the block.
- Dependency/integration: address companion to `tpc0_cfg_masks.h`; consumers must combine these offsets with the corresponding field macros to program TPC descriptors and control execution. Risks are dominated by the duplicated kernel-vs-QM structure and long contiguous descriptor tables, where a single index or offset mistake will silently target the wrong tensor slot or path. Study notes: the register organization is regular enough to justify generated access helpers or table-driven metadata in higher-level code.
