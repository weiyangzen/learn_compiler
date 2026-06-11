# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_hw.h

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_hw.h`
- Purpose: public hardware-subsystem state and wrapper API.
- Important symbols: `struct ivpu_addr_range`, `struct ivpu_hw_info` with MMIO ranges, PLL values, HWS priority-band tunables, fuse/SKU/config, and firewall IRQ counter; inline wrappers for buttress/IP helpers.
- Dependencies/integration: shared state holder for `ivpu_hw.c`, FW boot-param generation, debugfs, and other subsystems.
- Risks/study notes: `ivpu_hw_range_size()` treats `end` as exclusive; all range validation code must match that convention.
