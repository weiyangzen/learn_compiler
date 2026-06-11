# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.h

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.h`
- Purpose: register lists, field macros, mailbox payload unions, and create/destroy prototypes for the DMCU block.
- Important symbols/config: `DMCU_*_REG_LIST`, `DMCU_MASK_SH_LIST_*`, `struct dce_dmcu_registers`, `struct dce_dmcu_shift`, `struct dce_dmcu_mask`, and PSR payload unions `dce_dmcu_psr_config_data_reg{1,2,3}`.
- Integration role / risks / study notes: the bitfield unions document the mailbox ABI used by `dce_dmcu.c`; these layouts are critical for firmware compatibility, especially `allow_smu_optimizations` in reg1 and PSR-level packing in reg3.
