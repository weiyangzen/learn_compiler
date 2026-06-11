# Research: sources/bpf-next/arch/mips/loongson64/Kconfig

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson64/Kconfig`
Purpose: declares `CONFIG_RS780_HPET`, a currently `BROKEN` option selecting `MIPS_EXTERNAL_TIMER` for RS780/SBX00 HPET support. Integration note: this directly gates inclusion of `hpet.o` and changes timer initialization paths.
