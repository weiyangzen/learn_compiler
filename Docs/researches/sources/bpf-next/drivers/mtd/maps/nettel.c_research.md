# Research: sources/bpf-next/drivers/mtd/maps/nettel.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/nettel.c`
- Complex SnapGear/SecureEdge map driver for AMD SC520 systems, dynamically remapping PAR registers to discover either a small AMD boot flash plus Intel main flash or Intel-only boot layouts. Key mechanisms are the SC520 `PAR` encoding macros, MMCR mapping, runtime reprobe of Intel windows, and a reboot notifier that forces Intel flash back to read mode.
- Dependencies are deep board/chipset knowledge (`CONFIG_MTD_CFI_INTELEXT`, SC520 PARs, cache flushes, CFI private commands). Study notes: this file is valuable for understanding pre-DT, pre-platform-driver map orchestration; risk is complexity rather than a single obvious local bug.
