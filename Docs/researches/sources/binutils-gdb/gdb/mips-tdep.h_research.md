# Research: sources/binutils-gdb/gdb/mips-tdep.h

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/mips-tdep.h`
- Purpose: central MIPS GDB target header, defining ABI/ISA/FPU enums, public register numbering, per-architecture `mips_gdbarch_tdep`, and cross-file helpers used by MIPS native/core/unwind code.
- Important symbols/config: `enum mips_abi`, `enum mips_isa`, `struct mips_regnum`, `struct mips_gdbarch_tdep`, fixed register constants like `MIPS_SP_REGNUM`, `MIPS_RA_REGNUM`, `MIPS_EMBED_PC_REGNUM`, and exported target descriptions `mips_tdesc_gp32`/`mips_tdesc_gp64`.
- Dependencies/integration: depends on `gdbarch`, `objfiles`, target descriptions, and minimal-symbol target flags; compressed-ISA tagging is encoded via `MSYMBOL_TARGET_FLAG_MIPS16`/`MICROMIPS`, so symbol metadata and PC handling are coupled.
- Risks/study notes: `mips_gdbarch_tdep` mixes ELF-derived facts, ABI policy, and runtime register-layout quirks; code using `mips64_transfers_32bit_regs_p` or `register_size_valid_p` must handle endian/left-alignment carefully. `ISA_MIPS = -1` is intentional and tied to external string tables.
