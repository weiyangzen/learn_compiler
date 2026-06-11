# Research: sources/elfutils/tests/run-addr2line-alt-debugpath.sh

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/run-addr2line-alt-debugpath.sh`
Purpose: verifies `addr2line --debuginfo-path` can locate detached debuginfo outside the binary tree. Important symbols/config: uses `strip -f` to produce `${abs_test_debugdir}/bin/testfile-inlines.debug` and stripped binary `${abs_test_bindir}/bin/testfile-inlines`; then queries addresses through `addr2line --debuginfo-path=...`. Dependencies: `test-subr.sh`, built `strip` and `addr2line`, directory creation/removal via shell. Integration role: covers separate-debug-file discovery under alternate roots. Risks/study notes: layout assumptions are encoded in directory names, and cleanup is manual but straightforward.
