# Research: sources/binutils-gdb/gold/testsuite/section_sorting_name.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/section_sorting_name.sh`
- Purpose: order-check oracle for `--sort-section=name`.
- Deps/role: `awk` ensures symbol `A` appears before symbol `B` in dump output, across `.text`, `.data`, `.bss`. Risk/study: only relative order matters; addresses need not be parsed numerically.
