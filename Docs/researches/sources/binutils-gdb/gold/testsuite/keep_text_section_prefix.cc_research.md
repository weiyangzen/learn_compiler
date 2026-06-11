# Research: sources/binutils-gdb/gold/testsuite/keep_text_section_prefix.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/keep_text_section_prefix.cc`
Purpose: emits functions into `.text.hot`, `.text.unlikely`, `.text.startup`, `.text.exit`, and plain `.text` prefixed sections. Important symbols are `unlikely_foo`, `hot_foo`, `startup_foo`, `exit_foo`, `regular_foo`, and `main`; integration is to test linker section bucketing by text prefix. Risk/study: uses `extern "C"` to stabilize symbol names.
