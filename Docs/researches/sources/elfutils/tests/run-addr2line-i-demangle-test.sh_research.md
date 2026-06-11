# Research: sources/elfutils/tests/run-addr2line-i-demangle-test.sh

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/run-addr2line-i-demangle-test.sh`
Purpose: checks `addr2line -C -f -i` output for inline stacks with demangled function names. Important symbols/config: same demangler skip gate as other C++ tests; fixture is `testfile-inlines`; expected output includes both inline explanation lines and demangled terminal frames like `bar()`/`foo()`/`fu()`. Dependencies: `test-subr.sh`, `addr2line`, demangler support. Integration role: validates the demangling path specifically for inline-chain presentation. Risks/study notes: exact formatting is part of the contract here, so any presentational tweak will fail the test.
