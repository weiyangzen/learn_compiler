# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/endcases.c

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/synprog/endcases.c`
Purpose-built source-mapping stressor for profilers/debuggers: `endcases()` repeatedly exercises locally inlined code, header-defined inline code, macros, and function bodies assembled through `#include` fragments (`inc_*` headers), then logs timing. Important symbols are `burncpu`, `xinline_code`, `s_inline_code`, `ext_inline_code`, and the include-spliced functions `inc_brace/inc_body/inc_entry/inc_middle/inc_exit`; dependencies are `stopwatch.h` plus the header fragments, and the main risk/study point is that syntax is intentionally unnatural and fragile because line attribution corner cases are the test.
