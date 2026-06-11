# Research: sources/binutils-gdb/gdb/s390-linux-tdep.h

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/s390-linux-tdep.h`
- Purpose: declarations for Linux-specific s390 regset helpers, section sizes, register-class macros, and exported target descriptions.
- Important symbols/configuration:
  - Register-class macros: `S390_IS_GREGSET_REGNUM`, `S390_IS_FPREGSET_REGNUM`, `S390_IS_TDBREGSET_REGNUM`.
  - Core-note sizes: `s390_sizeof_gregset`, `s390x_sizeof_gregset`, `s390_sizeof_fpregset`, `s390_sizeof_tdbregset`.
  - Extern regsets and target-description objects for all supported Linux feature combinations.
- Dependencies/integration:
  - Consumed by both native backend (`s390-linux-nat.c`) and Linux tdep implementation (`s390-linux-tdep.c`).
  - Depends on `gdbsupport/tdesc.h` for `const_target_desc_up`.
- Risks:
  - The size constants are ABI-critical; mismatch would break regset/core-note parsing.
- Study notes: this header is the narrow shared ABI surface for Linux-specific s390 register-set and target-description plumbing.
