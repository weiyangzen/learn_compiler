# Research: sources/binutils-gdb/gold/testsuite/script_test_5.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_5.cc`
- Purpose: tests that `.text.foo` is not auto-renamed into `.text` when a linker script with `SECTIONS` is present.
- Symbols/config: `t1()` explicitly placed in `.text.foo`, simple `main`. Role: produces the uncovered input section that the script test inspects. Risk/study: runtime is trivial; the real oracle is section naming.
