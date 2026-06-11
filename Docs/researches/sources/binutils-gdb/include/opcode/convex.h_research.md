# Research: sources/binutils-gdb/include/opcode/convex.h

Source group: `group-000484-99ec7bd1a03b`
Grouped report: `Docs/researches/groups/group-000484-99ec7bd1a03b_research.md`

## `sources/binutils-gdb/include/opcode/convex.h`
- Purpose: data tables for Convex instruction disassembly, mapping encoded forms to mnemonic/opcode fragments, operand forms, and register-name strings.
- Important symbols: operand/form constants like `rrr`, `a3`, `pcrel`; register-class constants like `V`, `S`, `PSW`, `PC`; register-name array `op[]`; large `format*`/`e0_format*`/`e1_format*` tables of `struct formstr`; mnemonic fragment tables `lop[]` and `rop[]`.
- Dependencies/configuration: this file is not standalone in the provided view. It relies on `struct formstr` being defined elsewhere. It also defines actual global arrays directly in the header, which implies it is intended for single translation-unit inclusion or older-style inclusion patterns.
- Integration role: likely a decoder lookup source where an instruction format selects one of these tables, then a `formstr` entry combines a base mnemonic index (`lop`), suffix index (`rop`), operand pattern, and register classes to produce disassembly.
- Risks: because full type definitions are absent here, consumers depend on external agreement about `struct formstr` layout. Defining non-`static` arrays in a header is fragile for modern multi-TU builds. Many zero-filled slots appear reserved/unused; index integrity is critical.
- Study notes: do not try to infer missing struct layout beyond visible initializer shape. The clearest facts available are that the tables are indexed decode maps and `lop`/`rop` provide mnemonic base/suffix string composition.
