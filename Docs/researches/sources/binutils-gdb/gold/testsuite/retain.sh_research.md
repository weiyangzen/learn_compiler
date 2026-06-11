# Research: sources/binutils-gdb/gold/testsuite/retain.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/retain.sh`
- Purpose: post-link oracle for `SHF_GNU_RETAIN` behavior. `check()` counts regex matches in `retain_*.out`, and the script also rejects any surviving `discard` symbol text.
- Deps/role: uses `$EGREP`, `grep`, `wc`; validates symbol retention, GC, and retained array dynamic tags. Risk/study: regexes assume exact `nm`/dump formatting, so tool-output drift can break the test.
