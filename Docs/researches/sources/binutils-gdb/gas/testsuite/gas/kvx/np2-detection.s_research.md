# Research: sources/binutils-gdb/gas/testsuite/gas/kvx/np2-detection.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/kvx/np2-detection.s`
Purpose: tiny KVX test for “non power of two” or special immediate-pattern detection in assembler diagnostics/encoding. Important symbols/config: `addd` with `-512` and repeated `make` forms for `0x7fffffff7fffffff` and `0`. Dependencies/integration: stresses immediate canonicalization in one packet terminated by `;;`. Risks/study notes: repeated `make` lines imply the test cares about emitted encoding or warning stability, not program semantics.
