# Research: sources/binutils-gdb/bfd/cpu-spu.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-spu.c`
- Purpose: defines the SPU target as a single exported architecture descriptor with printable name `spu:256K`.
- Important symbols/deps: `spu_compatible()` only permits compatibility when `b->arch == bfd_arch_spu`, then defers to `bfd_default_compatible`.
- Integration/risk/study: intentionally isolates SPU from other architectures; there is only one machine node, so any future subtype work would need new chaining and compatibility rules.
