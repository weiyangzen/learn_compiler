# Research: sources/binutils-gdb/gdb/m32r-tdep.h

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/m32r-tdep.h`
- Purpose: small public interface for M32R target-dependent code.
- Important symbols: `m32r_gdbarch_tdep`, `enum m32r_regnum`, `M32R_NUM_REGS`.
- Configuration: exposes canonical register numbers, including ABI-significant aliases like `ARG1_REGNUM`, `ARGN_REGNUM`, `RET1_REGNUM`.
- Dependencies: only `gdbarch.h`.
- Integration role: shared contract for native/Linux target code and generic M32R gdbarch initialization.
- Risks: Linux native code assumes `M32R_NUM_REGS` includes `EVB`, then subtracts one; any renumbering here would ripple into regmaps elsewhere.
- Study notes: register enum values are referenced directly by hard-coded arrays in both `m32r-linux-nat.c` and `m32r-linux-tdep.c`.
