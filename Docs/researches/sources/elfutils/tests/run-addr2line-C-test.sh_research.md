# Research: sources/elfutils/tests/run-addr2line-C-test.sh

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/run-addr2line-C-test.sh`
Purpose: shell regression for `src/addr2line` option parsing/equivalence with demangling enabled. Important symbols/config: skips with exit `77` if `ELFUTILS_DISABLE_DEMANGLE` is set; sources `test-subr.sh`; runs three option orderings (`-Cfi`, `-fCi`, `-fiC`) against `testfile-inlines` and expects identical pretty-printed inline stacks. Dependencies: built `addr2line`, `testfiles` fixture setup from `test-subr.sh`. Integration role: confirms CLI flag composition does not change semantics. Risks/study notes: expected output hardcodes addresses and demangled names, so fixture drift will break it.
