# Research: sources/binutils-gdb/opcodes/sh-opc.h

Source group: `group-000577-7802139c5957`
Grouped report: `Docs/researches/groups/group-000577-7802139c5957_research.md`

## `sources/binutils-gdb/opcodes/sh-opc.h`
Purpose: SH opcode schema header plus, under `DEFINE_TABLE`, the full opcode database. It centralizes encoding descriptors, operand kinds, and architecture capability sets for both assembly and disassembly.

Important symbols/configuration:
- `sh_nibble_type`: pattern language for nibble matching, immediates, branches, DSP/PPI forms, and SH-2A 32-bit extensions (`DISP*_12*`, `IMM0_20*`, `PPI`, `REPEAT`).
- `sh_arg_type`: output/parse operand taxonomy for general regs, DSP regs, FPU regs, special registers, and addressing modes.
- Architecture bitsets/macros: `arch_sh*`, `arch_op32`, `SH_MERGE_ARCH_SET_VALID`, inheritance-style “*_up” sets.
- `sh_opcode_info`: `{ name, arg[4], nibbles[9], arch }`.
- `sh_table[]`: the actual instruction database; includes aliases, DSP forms, and SH-2A 32-bit opcodes when `arch_op32` is ORed into `arch`.

Dependencies/integration role:
- Depends on `bfd.h` for machine integration.
- Exposes architecture conversion functions implemented elsewhere (`bfd/cpu-sh.c`).
- Serves as the shared contract for SH assembler/disassembler logic; `sh-dis.c` is effectively a table interpreter for this file.

Risks:
- The `arch` field mixes ISA membership with opcode annotations like `arch_op32`; that is compact but easy to misuse.
- The table contains aliases with identical encodings (`bt.s`/`bt/s`, `muls.w`/`muls`, etc.), so output spelling is order-sensitive.
- Macro-heavy architecture inheritance is powerful but hard to audit for coverage mistakes.
- Conditional table definition via `DEFINE_TABLE` means inclusion discipline matters to avoid multiple definitions.

Study notes:
- Treat this as the SH ISA DSL: `nibbles[]` encodes the matcher, `arg[]` encodes rendering/parsing.
- Understanding the “*_up” arch sets is essential; they explain why one opcode is visible for multiple BFD machine selections.
- The SH-2A 32-bit encodings are easy to spot by longer `nibbles[]` sequences plus `arch_op32`.
