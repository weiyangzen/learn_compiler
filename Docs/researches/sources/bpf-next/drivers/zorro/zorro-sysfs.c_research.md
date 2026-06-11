# Research: sources/bpf-next/drivers/zorro/zorro-sysfs.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/zorro-sysfs.c`
- Purpose: sysfs attribute layer for Zorro devices, exposing scalar attributes (`id`, `type`, `serial`, resource fields, `modalias`) and a binary `config` file.
- Dependencies/integration: attribute groups are attached through `zorro_bus_type.dev_groups` in `zorro-driver.c`. Risks/study notes: `config` reconstructs `struct ConfigDev` rather than dumping device memory, so it is an ABI-format compatibility shim.
