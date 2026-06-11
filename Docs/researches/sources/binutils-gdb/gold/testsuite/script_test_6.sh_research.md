# Research: sources/binutils-gdb/gold/testsuite/script_test_6.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_6.sh`
- Purpose: validates `-Ttext`, `-Tdata`, and `-Tbss` overrides when a script is also in play.
- Deps/role: regexes expected VMAs for `.text`, `.data`, `.bss`. Risk/study: this is about command-line precedence over script defaults.
