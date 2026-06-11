# Research: sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/reset.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/reset.c`
Purpose: board-specific reboot preparation. `mach_prepare_reboot()` pulses bit 2 of `LOONGSON_GENCFG`; shutdown hook is empty. Integration role is to supply the weak/common reset layer with board electrical sequencing.
