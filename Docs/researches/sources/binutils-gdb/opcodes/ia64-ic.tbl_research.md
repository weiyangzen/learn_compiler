# Research: sources/binutils-gdb/opcodes/ia64-ic.tbl

Source group: `group-000551-ed87c7765c39`
Grouped report: `Docs/researches/groups/group-000551-ed87c7765c39_research.md`

## `sources/binutils-gdb/opcodes/ia64-ic.tbl`
Purpose: declarative instruction-class taxonomy used to map concrete opcodes onto dependency/resource classes.

Important symbols/configuration:
- Format is `Class; Events/Instructions`.
- Classes can include:
  - other classes via `IC:...`
  - concrete mnemonics
  - comments/filters in brackets, e.g. `fcmp[Field(sf)==s0]`
  - format restrictions, e.g. `br.call[Format in {B5}]`
  - exclusion/composite syntax via backslash, interpreted by `fetch_insn_class()`
  - note annotations like `+11`, `+15`, `+16`.
- Coverage spans broad groups (`gr-readers`, `pr-writers`, `priv-ops`) and fine-grained subcases (specific AR/CR register movements, branch forms, speculative loads, predicate writer families).

Dependencies:
- Consumed by `ia64-gen.c`; names must align with opcode mnemonics and the generator’s special-case parser.

Integration role:
- This table is the policy layer for dependency assignment. It lets the generator avoid embedding all hazard information directly in every opcode row.

Risks:
- Matching is string-driven and tightly coupled to generator heuristics like `Field(...)` and `Format in {...}` parsing.
- The table is dense and overlapping; small naming changes can silently remap dependencies.
- Sentinel classes like `none`, `ReservedBQP`, `ReservedQP` have special semantic meaning in the generator.

Study notes:
- Many `mov-*` classes exist solely to disambiguate register-file/control-register resource usage.
- Predicate note `+11` is treated specially by generator code.
- This file is a major source of behavioral meaning despite not containing executable code.
