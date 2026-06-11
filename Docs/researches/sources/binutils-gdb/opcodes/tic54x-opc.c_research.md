# Research: sources/binutils-gdb/opcodes/tic54x-opc.c

Source group: `group-000579-3044d95c2a84`
Grouped report: `Docs/researches/groups/group-000579-3044d95c2a84_research.md`

## `sources/binutils-gdb/opcodes/tic54x-opc.c`
- Purpose: table-driven opcode and symbol database for TMS320C54X in GNU opcodes. This file is mostly declarative; it defines register names, memory-mapped register aliases, condition/status symbol maps, and the main instruction template tables.
- Important symbols/configuration:
  - `tic54x_regs`: standalone AR0-AR7 register aliases not covered by MMR tables.
  - `tic54x_mmregs`: large symbol map for status/MM registers and peripheral aliases, including chip-specific names noted only in comments.
  - `tic54x_condition_codes`, `tic54x_cc2_codes`, `tic54x_cc3_codes`: encode condition mnemonics into bit patterns; local `#define`s like `CCEQ`, `CCOV`, `CCTC` make the encoding table readable.
  - `tic54x_status_bits`, `tic54x_misc_symbols`: special symbolic operands such as `TC`, `OVM`, `ARP`, `DP`, `ASM`, `TS`.
  - `tic54x_unknown_opcode`: fallback template.
  - `tic54x_optab`: main opcode table. Fields encode mnemonic, size/operand counts, opcode/mask, operand forms (`OP_*`), flags (`FL_*`, `B_*`), and optional extension encoding.
  - `tic54x_paroptab`: parallel-instruction templates.
  - Macros `ZPAR`, `REST`, `XREST` compress repeated zero/default initializer tails.
- Dependencies:
  - `opcode/tic54x.h` defines `tic54x_symbol`, `insn_template`, operand kinds, and flag bits.
  - `dis-asm.h` / `sysdep.h` provide libopcodes environment.
  - A comment explicitly ties opcode ordering to `gas/config/tc-tic54x.c` hashing/scanning behavior.
- Integration role:
  - Central shared metadata for assembler/disassembler matching.
  - Ordering is semantically significant: identically named opcodes must stay consecutive; `PREFER` and `SRC` comments mark resolution priorities for ambiguous operand patterns.
  - Includes pseudo-op (`ldx`) and undocumented opcode (`estop`) entries, so the table is not limited to architecturally canonical instructions.
- Risks:
  - Chip applicability is mostly documented in comments, not encoded in the visible table entries, so correctness depends on external filtering.
  - Duplicate mnemonic families (`add`, `ld`, `sub`, etc.) are fragile: reordering can change parse/disassembly behavior.
  - Alias-heavy symbol tables can hide collisions; e.g. the same numeric register appears under multiple names.
  - Parallel table assumes “all parallel instructions have at least three operands”; any future exception would require format changes.
- Study notes:
  - Read this as a pattern-priority table, not just an opcode list.
  - Compare entries sharing a mnemonic to see how operand classes and flags disambiguate encodings.
  - The `FL_EXT` rows are worth tracing first; they use secondary opcode fragments beyond the base mask/match pair.
