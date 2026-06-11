# Research: sources/binutils-gdb/gdb/arch/loongarch.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/loongarch.h`
- Purpose: shared LoongArch arch metadata: register numbering, floating-point type enum, LBT sizing, and the feature key used for target-description/gdbarch selection.
- Important symbols: `enum loongarch_regnum`, `enum loongarch_fputype`, `LOONGARCH_LBT_REGS_SIZE`, and `struct loongarch_gdbarch_features`.
- Dependencies/integration: included by both GDB and gdbserver; exposes either `loongarch_create_target_description` or cached `loongarch_lookup_target_description` depending on `GDBSERVER`.
- Risks/study notes: `loongarch_gdbarch_features::operator==` and `hash()` only use `xlen`, ignoring `fputype`. That means distinct feature sets can collide and compare equal, which directly undermines cache correctness and architecture matching.
