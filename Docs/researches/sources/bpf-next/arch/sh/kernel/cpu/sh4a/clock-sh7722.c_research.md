# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7722.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/clock-sh7722.c`
- SH7722 clock tree adds three divider classes: normal DIV4, DIV4-enable (`IRDACLKCR`), and DIV4-reparent (`SCLKA/BCR`), plus MSTP clocks keyed by `HWBLK_*` enums from `cpu/sh7722.h`. `lookups[]` binds those hardware blocks to concrete device IDs.
- This file is a bridge between SoC-wide clock topology and per-driver names. Risk/study point: `HWBLK_NR` indexing is external ABI from the header, so enum drift would corrupt the clock-to-block mapping.
