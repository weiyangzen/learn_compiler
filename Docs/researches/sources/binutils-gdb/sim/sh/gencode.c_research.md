# Research: sources/binutils-gdb/sim/sh/gencode.c

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/sh/gencode.c`
Purpose: build-time generator for SH simulator decode tables, generated interpreter fragments, and opcode metadata.

Important symbols/configuration:
- Core opcode schema: `op` struct with `defs`, `refs`, mnemonic `name`, bit-pattern `code`, emitted semantic lines `stuff[]`.
- Large opcode inventories: `tab[]`, `movsxy_tab[]`, `ppi_tab[]`.
- Generation modes via CLI:
  - `-t`: pretty opcode table
  - `-d`: opcode `#define`s
  - `-s`: decode tables
  - `-x`: simulator `switch` body (`code.c`)
  - `-p`: PPI interpreter (`ppi.c`)
- Expansion/generation helpers: `expand_opcode`, `filltable`, `gensim_caselist`, `ppi_filltable`, `ppi_gensim`, `dumptable`.

Dependencies:
- Standard C + `libiberty.h`.
- Consumed by build rules in `sim/sh/local.mk`; generated outputs are included into `interp.c`.

Integration role:
- Encodes SH ISA semantics declaratively and emits the interpreter artifacts used at runtime.
- Bridges assembler-style opcode patterns to dense jump tables and switch-case bodies.

Risks:
- Generator correctness is critical; bugs silently become large-scale simulator decode bugs.
- Pattern language is custom and compact; hard to modify safely without understanding all wildcard forms.
- Many emitted semantic snippets are string fragments, so compile-time checking only happens after generation.

Study notes:
- `tab[]` is the main ISA description; study a few entries plus `gensim_caselist` to see how patterns become executable code.
- Conflict reporting exists (`-w`) and is useful when changing opcode patterns.
- `sorttab` stabilizes ordering so later, more-specific entries can override earlier generic ones.
