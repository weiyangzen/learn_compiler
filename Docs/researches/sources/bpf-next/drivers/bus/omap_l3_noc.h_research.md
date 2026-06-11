# Research: sources/bpf-next/drivers/bus/omap_l3_noc.h

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/omap_l3_noc.h`
- Purpose: private header defining OMAP L3 NoC register offsets, bit fields, runtime structures, and large SoC-specific topology tables for targets, flag muxes, and masters.
- Important symbols: `struct l3_masters_data`, `struct l3_target_data`, `struct l3_flagmux_data`, `struct omap_l3`, `l3_transaction_type[]`, and the SoC descriptors `omap4_l3_data`, `omap5_l3_data`, `dra_l3_data`, `am4372_l3_data`.
- Dependencies/integration: consumed by `omap_l3_noc.c`; the static tables are the real decode database for IRQ handling, master-name lookup, and per-module error-source routing.
- Risks/study notes: data quality matters here more than algorithmic complexity. Visible oddities include duplicate master IDs in `dra_l3_masters[]`, many `"RESERVED"`/`NULL` target slots, and mutable `char *` fields that are effectively constant data.
