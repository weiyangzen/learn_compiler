# Research: sources/binutils-gdb/gold/testsuite/script_test_13.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_13.sh`
- Purpose: checks that internally created relocation section `.rel.dyn`/`.rela.dyn` lands at address `0x10000`.
- Deps/role: grep with ERE over `script_test_13.stdout`. Risk/study: tolerant to REL vs RELA, but still tied to exact output layout.
