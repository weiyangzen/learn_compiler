# Research: sources/binutils-gdb/gas/testsuite/gas/arc/add_s-err.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/add_s-err.s`
Purpose: negative test for ARC EM code-density `add_s` restrictions. Important symbols/config: `dg-options "--mcpu=arc700"` and inline `dg-error` expectations for register class and immediate bounds. Dependencies: testsuite harness plus architecture gating in ARC backend. Integration role: verifies `add_s` is rejected on non-ARCv2/invalid operand combinations. Risks/study: best read with `dg-error` strings as expected behavior contract.
