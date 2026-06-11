# Research: sources/binutils-gdb/opcodes/ia64-opc-b.c

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-opc-b.c`
Purpose: source opcode table for IA-64 B-unit branch/control-flow instructions.

Important symbols/configuration:
- Bitfield macros cover branch-type and hint/control fields (`bBtype`, `bPa`, `bWha`, `bWhc`, `bPr`, `bX6`).
- Composite macros generate large branch families for direct/indirect branches, calls, returns, loop branches, and branch prediction hints.
- `B0` vs `B` distinguish output counts/types; some rows are slot-restricted or modify rotating register state via flags like `MOD_RRBS`, `SLOT2`, `LAST`, `PRIV`, `NO_PRED`.

Dependencies:
- `ia64-opc.h` for operand/flag definitions such as `TGT25c`, `B1`, `B2`, `TAG13`, `PSEUDO`.

Integration role:
- Encodes the branch-space explosion in a maintainable macro-heavy form; generator later deduplicates common prefixes/completers.

Risks:
- Heavy macro reuse can hide that many mnemonics share identical encodings and differ only by pseudo status.
- Control-flow flags (`MOD_RRBS`, `LAST`, `NO_PRED`) materially affect scheduling/semantic interpretation and are easy to miss in reviews.
- Direct and indirect branch families coexist with similar names; class/dependency mapping must distinguish them correctly.

Study notes:
- IA-64 branch mnemonics encode branch prediction and “few/many/clr” completers as part of the name.
- `brp*` rows are prediction instructions, not branches themselves, and carry `TAG13`-style operands.
