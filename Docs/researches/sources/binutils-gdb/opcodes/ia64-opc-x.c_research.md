# Research: sources/binutils-gdb/opcodes/ia64-opc-x.c

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-x.c`
- Purpose: defines `ia64_opcodes_x[]`, the IA-64 X-unit opcode table.
- Important symbols/config:
  - `X0`/`X` distinguish X-unit subtypes.
  - Bitfield macros `bBtype`, `bD`, `bPa`, `bPr`, `bVc`, `bWha`, `bX3`, `bX6`, `bY` plus masks encode branch and long-immediate layouts.
  - Composite macros like `OpX3X6`, `OpBtypePaWhaDPr`, `OpPaWhaD` generate compact table entries.
- Dependencies:
  - Includes [ia64-opc.h] for common opcode helpers, operand aliases, and flags.
  - Uses operand ids like `IMMU62`, `IMMU64`, `TGT64`, `B1`.
- Integration role:
  - Provides X-slot support for `break.x`, `nop.x`, `hint.x`, `movl`, and the long-branch/call families (`brl*`).
  - Encodes numerous mnemonic aliases and pseudo forms around branch prediction/completion spellings (`few`, `many`, `clr`, `sptk`, `spnt`, `dptk`, `dpnt`).
- Risks:
  - Branch families are expanded by macros; semantic differences are compressed into small bitfields, so off-by-one bit errors would be subtle.
  - Multiple identical encodings with and without `PSEUDO` make priority handling important downstream.
- Study notes:
  - `movl` is structurally different from branch forms; study it separately.
  - The two `BRL` macro phases correspond to unconditional long branches and long calls, with/without explicit branch register operands.
