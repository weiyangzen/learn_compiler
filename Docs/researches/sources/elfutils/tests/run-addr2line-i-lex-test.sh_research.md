# Research: sources/elfutils/tests/run-addr2line-i-lex-test.sh

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/run-addr2line-i-lex-test.sh`
Purpose: inline-line test for lexical block/inlining corner cases in `addr2line -i`. Important symbols/config: comments document the small C++ fixture; single-address queries check whether one or two source locations are returned; final combined run checks function-name output. Dependencies: `test-subr.sh`, `addr2line`, `testfile-lex-inlines` fixture. Integration role: regression coverage for inline attribution when the call occurs inside a nested lexical block. Risks/study notes: relies on precise optimized code layout (`0x680`/`0x690` addresses), so compiler or fixture changes can invalidate expectations.
