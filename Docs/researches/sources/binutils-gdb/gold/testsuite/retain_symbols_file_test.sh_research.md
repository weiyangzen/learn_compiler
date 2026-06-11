# Research: sources/binutils-gdb/gold/testsuite/retain_symbols_file_test.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/retain_symbols_file_test.sh`
- Purpose: validates `-retain-symbols-file` filtering by checking required and forbidden names in `retain_symbols_file_test.stdout`.
- Deps/role: plain `grep` over `nm` output. Risk/study: demangled-name matching is intentionally exact (`t1` present, `t1()` absent), so tool formatting is part of the contract.
