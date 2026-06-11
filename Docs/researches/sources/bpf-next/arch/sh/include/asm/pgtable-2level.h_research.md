# Research: sources/bpf-next/arch/sh/include/asm/pgtable-2level.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/pgtable-2level.h`
- Purpose/key symbols: Two-level page-table geometry for legacy SH MMUs. Defines `PAGETABLE_LEVELS=2`, PTE/PGD shifts, and pointer counts.
- Dependencies/integration/risks: Included by `pgtable.h` when `CONFIG_X2TLB` is off. Geometry must stay consistent with hardware page-table walkers and generic MM macros.
