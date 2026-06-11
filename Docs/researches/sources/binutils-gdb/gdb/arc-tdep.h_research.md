# Research: sources/binutils-gdb/gdb/arc-tdep.h

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/arc-tdep.h`
- Defines ARC’s internal register numbering, architecture constants, target-dependent state, and shared helper APIs used by Linux/Newlib/native code.
- `enum arc_regnum` is central: it keeps GDB regnums aligned with hardware numbering, includes pseudo/non-real slots like `ARC_RESERVED_REGNUM` and `ARC_LIMM_REGNUM`, and appends AUX registers such as `PC`, `STATUS32`, `LP_*`, `BTA`, and `ERET`.
- `arc_gdbarch_tdep` stores OS/environment-specific state layered on top of the core ARC architecture: `jb_pc`, hardware-loop presence, sigtramp detector, sigcontext locator, and signal-context register offsets.
- Inline helpers distinguish ARC600/700/ARCv2 and HS/EM subfamilies, which other files use to select breakpoints, disassembly behavior, and register availability.
- Study note: this header is the semantic backbone for the ARC subset; most other ARC files are thin OS/native layers built on these register numbers and `arc_gdbarch_tdep` fields.
