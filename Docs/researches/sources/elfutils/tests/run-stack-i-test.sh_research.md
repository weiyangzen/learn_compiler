# Research: sources/elfutils/tests/run-stack-i-test.sh

Source group: `group-004729-190f083f56a5`
Grouped report: `Docs/researches/groups/group-004729-190f083f56a5_research.md`

## `sources/elfutils/tests/run-stack-i-test.sh`
Purpose: validates `stack --inlines` and `--cfi-type` on the same inlined core dump, using raw names to avoid demangler variability. Important configuration: compares six-frame inline-expanded stacks, source-labeled output, and unwind provenance labels like `[initial]`, `[inline]`, `[eh_frame]`. Dependencies are `stack`, the dwarfinlines fixtures, and `test-subr.sh`. Integration role: regression for inline call-chain synthesis and unwind-method annotation. Risk/study note: the shared instruction address across inlined frames is intentional and central to the test.
