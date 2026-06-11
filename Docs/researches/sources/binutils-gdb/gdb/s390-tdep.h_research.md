# Research: sources/binutils-gdb/gdb/s390-tdep.h

Source group: `group-000352-56abfb9a5d5b`
Grouped report: `Docs/researches/groups/group-000352-56abfb9a5d5b_research.md`

## `sources/binutils-gdb/gdb/s390-tdep.h`
- Purpose: shared declarations/constants for the S/390 GDB backend. It defines ABI enums, target-dependent state, opcode constants used by lightweight decoders, hardware capability fallbacks, register numbering, and a few exported symbols.
- Important symbols:
  - `enum s390_abi_kind` and `enum s390_vector_abi_kind` control 31-bit vs zSeries and vector calling/return behavior.
  - `struct s390_gdbarch_tdep` stores the selected target description, ABI/vector ABI, pseudo-register numbering, optional feature flags, and the OS-specific syscall-record hook.
  - Opcode constants like `op1_lhi`, `op_lgr`, `op1_larl`, `op_basr`, `op1_brc` are the compact instruction vocabulary used in `s390-tdep.c`.
  - Register-number macros define the canonical raw register file layout from PSW through GS/GSBC, with `S390_NUM_REGS == 128`.
- Dependencies and configuration:
  - Depends on `gdbsupport/tdesc.h`, `prologue-value.h`, and `gdbarch.h`.
  - Exposes fallback `HWCAP_*` definitions if system headers do not provide them.
  - Declares generated default target descriptions `tdesc_s390_linux32` and `tdesc_s390x_linux64`.
- Integration role:
  - This header is the contract between the generic GDB architecture layer and the S/390 backend implementation.
  - The register numbering scheme here underpins DWARF mapping, pseudo-register composition, record/replay logging, target-description validation, and ABI-specific register usage throughout `s390-tdep.c`.
- Risks and study notes:
  - Register numbers are effectively ABI for the backend internals; reordering would break multiple tables and feature validation code.
  - `s390_gdbarch_tdep` defaults in the struct are neutral, but `s390_gdbarch_tdep_alloc` in the `.c` file still reinitializes many fields explicitly, so both definitions matter when auditing invariants.
  - The opcode enum is intentionally partial, not a full ISA description; only instructions needed by helper decoders are listed.
