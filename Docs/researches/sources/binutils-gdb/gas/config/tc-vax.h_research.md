# Research: sources/binutils-gdb/gas/config/tc-vax.h

Source group: `group-000204-6d6f7e0ee954`
Grouped report: `Docs/researches/groups/group-000204-6d6f7e0ee954_research.md`

## `sources/binutils-gdb/gas/config/tc-vax.h`
- Purpose: GAS target hook header for VAX.
- Important configuration: selects little-endian output, `TARGET_ARCH bfd_arch_vax`, object-format-dependent `TARGET_FORMAT`, `NO_RELOC`, and `NOP_OPCODE`.
- GAS hook wiring: exports `md_relax_table` as `TC_GENERIC_RELAX_TABLE`; under ELF, routes cons parsing/fixup creation through `vax_cons` and `vax_cons_fix_new`; sets `MD_APPLY_SYM_VALUE(FIX) 0`.
- Fixup policy: `tc_fix_adjustable(FIX)` is an inline macro with VAX-specific conditions, preserving PLT/GOT/vtable relocs and nonlocal PC-relative cases while allowing local/section-relative adjustment.
- Dependency surface: relies on object-format macros (`OBJ_AOUT`, `OBJ_ELF`, `TE_NetBSD`) and the C backend’s exported helpers.
- Risks/study notes: much of the backend policy lives in preprocessor logic here rather than functions, especially format selection and fixup adjustability. Read this together with `tc-vax.c` when debugging relocation behavior.
