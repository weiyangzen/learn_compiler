# Research: sources/bpf-next/include/linux/iscsi_ibft.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/iscsi_ibft.h`
Purpose: exposes the iSCSI Boot Firmware Table physical address and optional early reservation logic. Important symbols/config: global `ibft_phys_addr`, `reserve_ibft_region()`, and search bounds `IBFT_START`/`IBFT_END`; reservation is compiled only with `CONFIG_ISCSI_IBFT_FIND`, otherwise stubbed out. Dependencies: `phys_addr_t`. Risks/study notes: this is a narrow firmware-discovery hook; the fixed search window is the main visible policy.
