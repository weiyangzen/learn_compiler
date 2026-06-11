# Research: sources/bpf-next/arch/mips/lib/Makefile

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/Makefile`
Purpose: build list for MIPS arch-specific low-level library routines.

Important symbols/configuration: `lib-y` contains bitops/checksum/delay/memory/uaccess/uncached helpers; optional objects gated by `CONFIG_PCI`, `CONFIG_GENERIC_CSUM`, `CONFIG_CPU_GENERIC_DUMP_TLB`, `CONFIG_CPU_R3000`; also builds libgcc-style support objects.

Dependencies/integration: defines which optimized assembly/C implementations replace or augment generic kernel helpers.

Risks: none directly; this file determines ABI-support objects such as `__bswap*` and `__multi3`.

Study notes: use this as the index for low-level runtime support.
