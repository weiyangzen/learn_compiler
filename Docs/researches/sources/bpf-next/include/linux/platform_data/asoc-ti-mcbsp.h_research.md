# Research: sources/bpf-next/include/linux/platform_data/asoc-ti-mcbsp.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/platform_data/asoc-ti-mcbsp.h`
Platform-data definition for OMAP McBSP audio ports. It exposes optional request/free ops, register layout parameters (`buffer_size`, `reg_size`, `reg_step`), feature booleans (`has_wakeup`, `has_ccr`), and an SoC-specific clock override hook `force_ick_on()`. Study note: the register geometry fields imply the same driver supports multiple McBSP register layouts, making these values ABI-critical for MMIO access.
