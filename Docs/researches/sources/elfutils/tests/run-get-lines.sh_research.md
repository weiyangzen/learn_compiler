# Research: sources/elfutils/tests/run-get-lines.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-get-lines.sh`
Purpose: validates source line extraction with `get-lines` across normal binaries, CUs with zero lines, and DWP fixtures with dense inline-expanded line tables.

Important symbols/configuration: `testfiles testfile testfile2 testfilenolines`; multiple `testrun_compare` calls; expected lines include address, path, line/column, `is_stmt`, `end_seq`, `bb`, `prologue`, `epilogue`.

Dependencies/integration: uses `get-lines`, many fixtures, and `test-subr.sh`. Integration role is line-table decoding correctness, including empty tables and complex optimized C++/inline cases in DWP.

Risks/study notes: outputs are large and sensitive to compiler/debug producer details. The `testfilenolines` second CU with `0 lines` is the targeted edge case; the DWP sections show repeated addresses with multiple line states, important for inline/optimized code understanding.
