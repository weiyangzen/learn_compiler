# Research: sources/binutils-gdb/gdb/std-operator.def

Source group: `group-000357-302e6e1a06f5`
Grouped report: `Docs/researches/groups/group-000357-302e6e1a06f5_research.md`

## `sources/binutils-gdb/gdb/std-operator.def`
- Purpose: master operator/opcode definition list for GDB expressions, intended for macro expansion by other translation units.
- Important symbols: every `OP(...)` entry defines a standard expression opcode, covering binary, unary, ternary, language-specific, and immediate-operand operators such as `BINOP_ADD`, `OP_VAR_VALUE`, `UNOP_CAST`, `STRUCTOP_PTR`, `OP_FUNCALL`, Ada/Fortran extensions, and more.
- Dependencies: consumed by code that defines `exp_opcode`, expression serialization, parser tables, and evaluators.
- Integration role: single source of truth for the expression opcode universe; ordering and membership here shape parser/evaluator interoperability.
- Risks: this file is pure declarative infrastructure, so reorderings or deletions can ripple widely through expression encoding/decoding logic. Comments document implicit operand layouts that other code must obey exactly.
- Study notes: the comments are part of the ABI between parsers and evaluators; this file is worth reading alongside expression-building code, not in isolation.
