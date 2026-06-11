# Research: sources/binutils-gdb/gdb/arch/riscv.c

Source group: `group-000281-e1bda254c644`
Grouped report: `Docs/researches/groups/group-000281-e1bda254c644_research.md`

## `sources/binutils-gdb/gdb/arch/riscv.c`
- Purpose: builds RISC-V target descriptions from feature tuples and caches them in non-gdbserver builds.
- Important symbols: `riscv_create_target_description`, `riscv_lookup_target_description`, `riscv_gdbarch_features_hasher`, and `riscv_tdesc_cache`.
- Dependencies/integration: includes generated feature builders for `32bit-cpu`, `64bit-cpu`, `32bit-fpu`, `64bit-fpu`, and `rv32e-xregs`. It sets the architecture string like `riscv:rv32i`, `rv32e`, `rv64i`, optionally suffixed with `f/d/q`.
- Risks/study notes: the architecture string recognizes RV128 and `flen==16`, but feature creation only handles `xlen` 4/8 and `flen` 4/8. Vector creation is explicitly unsupported for locally constructed native tdescs and raises `error()` if `vlen != 0`.
