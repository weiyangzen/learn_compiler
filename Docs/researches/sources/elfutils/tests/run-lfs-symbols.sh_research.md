# Research: sources/elfutils/tests/run-lfs-symbols.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-lfs-symbols.sh`
Purpose: checks that built binaries avoid non-LFS glibc symbol usage when `_FILE_OFFSET_BITS` is enabled.

Important symbols/configuration: early guard on `config.h`; `LFS_FORMAT` AWK script filters undefined symbols from `nm -u` against `${abs_srcdir}/lfs-symbols`; `makeprint()` queries Automake variables; `testrun_lfs()` reports offenders.

Dependencies/integration: depends on `config.h`, `src/nm`, `make`, `gawk`, the `lfs-symbols` allow/deny list, and both normal/test program build products. It is a build-wide policy audit, not just a single-tool test.

Risks/study notes: relies on Makefile variables and symbol naming conventions, so build-system drift can break it. The initial negative control `testfile-nolfs` is important: if detection fails there, the test aborts with exit 99.
