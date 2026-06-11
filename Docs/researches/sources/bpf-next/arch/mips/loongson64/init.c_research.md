# Research: sources/bpf-next/arch/mips/loongson64/init.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/init.c`
Purpose: early Loongson64 architecture init, including firmware-mode selection, memory init, early serial, IRQ-domain prep, and bridge-specific early config. It sets `node_id_offset` via `ls7a_early_config`/`rs780e_early_config`/`virtual_early_config`, parses LEFI memory maps in `szmem()`, maps legacy ISA I/O into Logic PIO, and registers `loongson3_smp_ops`. Study note: this file is the central sequencing point tying together `env.c`, NUMA, DTB, and IRQ initialization.
