# Research: sources/bpf-next/arch/m68k/mac/config.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/config.c`
Core Macintosh platform configuration file: parses Mac bootinfo into `mac_bi_data`, selects machine callbacks in `config_mac()`, identifies the model via the large `mac_data_table`, and registers platform devices in `mac_platform_init()`. Important symbols include exported `macintosh_config`, SCC `platform_device`s, SCSI/IDE resource tables, and the model-specific feature matrix (`adb_type`, `via_type`, `scsi_type`, `ide_type`, `ether_type`, etc.). This file is the integration hub for the whole Mac port; risks are table-driven misclassification, many hard-coded MMIO/IRQ resources, and fallback model detection via `cpuid` when bootinfo is absent.
