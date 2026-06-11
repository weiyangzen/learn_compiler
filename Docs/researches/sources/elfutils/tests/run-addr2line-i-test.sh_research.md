# Research: sources/elfutils/tests/run-addr2line-i-test.sh

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/run-addr2line-i-test.sh`
Purpose: main inline-expansion regression suite for `addr2line`. Important symbols/config: comments capture two different source fixtures (`testfile-inlines` and `testfile-inlines-lto`); script checks plain `-i`, `-f -i`, `-a -f -i`, pretty-print forms, and an LTO-specific case with column output. Dependencies: `test-subr.sh`, built `addr2line`, inline-capable DWARF fixtures. Integration role: broad CLI/output contract test for inline stacks, symbol names, addresses, and LTO-produced DWARF. Risks/study notes: very output-sensitive and duplicated expectations make maintenance heavier, but the coverage is strong.
