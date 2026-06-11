# Research: sources/binutils-gdb/gdb/arch/riscv.h

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/riscv.h`
- Purpose: defines the feature key used to distinguish RISC-V gdbarch/tdesc configurations.
- Important symbols: `struct riscv_gdbarch_features` with `xlen`, `flen`, `vlen`, `embedded`, and register-presence booleans for `fcsr`, `fflags`, and `frm`; plus equality/hash operators.
- Dependencies/integration: used by both GDB and gdbserver; the fields are richer than LoongArch’s and match the cache key used in `riscv.c`.
- Risks/study notes: hash/equality cover all visible fields, which is good, but any future field added here must be included in both operators. The comments document valid ranges more fully than the creator currently supports.
