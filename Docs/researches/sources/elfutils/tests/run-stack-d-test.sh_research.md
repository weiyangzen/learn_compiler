# Research: sources/elfutils/tests/run-stack-d-test.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-stack-d-test.sh`
Purpose: validates `stack` behavior on a core file when using `--debugname` to recover inline-origin function names. Important configuration: derives `$STACKCMD` differently for installed vs build-tree runs, temporarily unsets `VALGRIND_CMD`, and compares output for raw names with/without `-d` and with `-s`. Dependencies are `stack`, `testfiledwarfinlines`, `testfiledwarfinlines.core`, and helper logic from `test-subr.sh`. Integration role: regression for symbol-name selection versus source-location resolution in presence of inlining. Risk/study note: the test documents the semantic distinction between symbolized top frame `fu` and debug-derived inline origin `fubar`.
