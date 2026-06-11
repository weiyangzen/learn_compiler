# Research: sources/bpf-next/net/hsr/hsr_device.h

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_device.h`
- Purpose: internal declarations for HSR device-management entry points.
- Important symbols: `hsr_dev_setup()`, `hsr_dev_finalize()`, `hsr_del_ports()`, `hsr_check_carrier_and_operstate()`, `hsr_get_max_mtu()`.
- Dependencies/integration: included by `hsr_main.c` and other HSR implementation files.
- Risks/study notes: thin interface layer; behavior is defined in `hsr_device.c`.
