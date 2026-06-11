# Research: sources/bpf-next/arch/openrisc/include/asm/bitops/ffs.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/bitops/ffs.h`
Purpose: user-facing `ffs()` acceleration using `l.ff1` when configured. Otherwise it falls back to generic `ffs`. Integration role: small utility primitive with ISA gating.
