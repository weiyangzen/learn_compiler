# Research: sources/binutils-gdb/zlib/contrib/puff/Makefile

Source group: `group-000670-b522d946470b`
Grouped report: `Docs/researches/groups/group-000670-b522d946470b_research.md`

## `sources/binutils-gdb/zlib/contrib/puff/Makefile`
- Purpose: tiny build/test harness for the standalone `puff` inflater example and its coverage mode.
- Important targets: `puff` builds `puff.o` + `pufftest.o`; `puft` adds `-fprofile-arcs -ftest-coverage`; `cov` drives a long set of crafted malformed/raw inputs through `puft`; `clean` removes binaries, objects, and coverage files.
- Dependencies/config: default `CFLAGS=-O`; assumes `cc`, `xxd`, and `gcov` are available; `zeros.raw` is used by `test` and `cov`.
- Integration role: not part of library build, but documents intended standalone compilation and exercises most decoder error paths.
- Risks/study notes: the coverage target is shell/tooling sensitive and Unix-centric; its explicit expected exit codes mirror `puff()`’s error taxonomy and are useful when studying decoder behavior.
