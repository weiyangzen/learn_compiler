# Research: sources/binutils-gdb/gprofng/src/Function.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Function.h`
- Purpose: declaration of `Function` and Java subclass `JMethod`.
- Important fields:
  - identity/metadata: `flags`, `module`, `line_first/line_last`, `size`, `img_offset`, `img_fname`, `chksum`
  - source/instruction state: `linetab`, `instrs`, `addrs`, `curr_srcfile`, `def_source`, `defaultDbeLine`
  - comparison/aliasing: `alias`, `usrfunc`, `derivedNode`, `comparable_name`
  - inline support: `inlinedSubr`, `inlinedSubrCnt`
- Important constants: function flags (`FUNC_FLAG_PLT`, `FUNC_FLAG_SIMULATED`, `FUNC_NOT_JNI`, etc.), `FUNC_NO_SAVE`, `FUNC_ROOT`, `MAXDBUF`.
- Integration role: `Histable` subtype used throughout symbolization, line/instruction tabs, comparison, and callstack attribution.
- Study notes: `cardinal()` resolves aliases; many operations assume callers have populated module/source data first.
