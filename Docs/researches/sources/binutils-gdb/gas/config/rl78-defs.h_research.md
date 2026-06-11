# Research: sources/binutils-gdb/gas/config/rl78-defs.h

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/rl78-defs.h`
This header is an internal interface for the RL78 assembler parser/encoder, declaring operand relocation mode constants (`RL78REL_*`), relaxation mode constants, lexer state, ISA queries, and the parser/code-emission entry points (`rl78_base*`, `rl78_field*`, `rl78_op`, `rl78_relax`, link-relax helpers, `rl78_parse`). It integrates the grammar/parser side with machine encoding and link-relaxation support, likely from lexer/parser-generated code and target backend implementation. Main study note is that this file is ABI-like for RL78 parsing internals: argument shapes and integer-coded modes matter, but semantics are defined elsewhere.
