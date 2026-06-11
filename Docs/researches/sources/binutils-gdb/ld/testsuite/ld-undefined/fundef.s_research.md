# Research: sources/binutils-gdb/ld/testsuite/ld-undefined/fundef.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-undefined/fundef.s`
Assembler undefined-symbol test matrix. It declares typed undefined function/data symbols and, under preprocessor conditionals (`BL`, `BLPLT`, `CALLPLT`, `HPPA`), emits calls/branches to them, plus data references via `.dc.a` to `undef_data`, `undef_pfun`, and `undef_notype`. Integration is harness-driven across multiple targets/relocation forms. Risk/study: symbol typing (`%function`, `%object`, notype) is the main dimension being tested.
