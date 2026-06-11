# Research: sources/bpf-next/drivers/soc/atmel/soc.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/atmel/soc.c`
- Purpose: built-in SoC identification for a wide range of AT91/SAMA/SAM families by reading CIDR/EXID from DBGU or CHIPID blocks.
- Important symbols: large `socs[]` match table built with `AT91_SOC()`; `at91_get_cidr_exid_from_dbgu()`, `at91_get_cidr_exid_from_chipid()`, `at91_soc_init()`, and `atmel_soc_device_init()`.
- Dependencies/config: OF compatible-node lookup, direct MMIO reads, `sys_soc` registration, family-specific match constants from `soc.h`.
- Integration role: converts raw chip IDs into standardized `soc_device` family/name/revision metadata.
- Risks: correctness is data-table driven, so bad CIDR/EXID constants would silently misidentify parts; fallback path returns `NULL` rather than structured errors in some cases.
- Study notes: later SoCs moved identification registers from DBGU into a dedicated CHIPID block, and the init path explicitly tries both.
