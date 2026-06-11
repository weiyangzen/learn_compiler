# Research: sources/binutils-gdb/gold/testsuite/script_test_15c.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_15c.sh`
- Purpose: checks orphan `.bss` is pushed to segment end and excluded from file image.
- Deps/role: same pattern style as `15a`, but for orphan-placement behavior. Risk/study: orphan handling is linker-policy sensitive, so this guards gold-specific behavior.
