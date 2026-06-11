# Research: sources/binutils-gdb/gas/config/bfin-aux.h

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/bfin-aux.h`
Purpose: declaration hub for Blackfin instruction-construction helpers used by the parser/code generator.

Important symbols/configuration:
- `REG_T` aliases `Register *` to keep prototypes compact.
- Large family of `bfin_gen_*` functions cover major ISA groups: DSP MAC/mult/ALU/shift, loads/stores, compare/logical/move, branches/calls, loops, stack ops, debug pseudo-ops, and multi-instruction bundling.
- `bfin_resource_conflict` and `bfin_gen_multi_instr` suggest packetization/resource checking for combined instructions.

Dependencies:
- Includes `bfin-defs.h` for `INSTR_T`, `Register`, `Expr_Node`, and related types.

Integration role:
- This header is the interface boundary between Blackfin parsing/semantic analysis and machine-code construction. Parser actions can stay declarative while emitters encapsulate encoding details.

Risks:
- Prototypes are highly positional and mostly untyped integers, so call-site mistakes are easy and hard to audit without matching definitions.
- ABI stability matters: parser-generated calls depend on parameter ordering rather than named structs.

Study notes:
- Useful as a map of instruction families supported by the Blackfin GAS port.
- To understand emitted encodings, pair each prototype with its implementation and the yacc/flex grammar actions that call it.
