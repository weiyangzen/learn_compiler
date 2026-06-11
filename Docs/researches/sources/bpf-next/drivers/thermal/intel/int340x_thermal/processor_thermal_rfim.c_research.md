# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_rfim.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_rfim.c`
Exposes Intel processor RFIM controls to sysfs under `fivr`, `dlvr`, and `dvfs`, translating attribute names to MMIO bitfields or mailbox commands via `proc_thermal_rfim_add()/remove()`. Key pieces are `struct mmio_reg`, `struct mapping_table`, the `RFIM_SHOW/RFIM_STORE` generators, and per-platform tables like `lnl_dlvr_mmio_regs`; dependencies are PCI MMIO, sysfs, and helper mailboxes from `processor_thermal_device.h`, with notable risks from module-global state (`dlvr_mapping`, `dlvr_mmio_regs_table`, `ddr_data_rate_reg`) shared across devices and loose mapped-string parsing.
