# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/cpa-addsub-bad.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/cpa-addsub-bad.s`
Negative tests for CPA scalar instructions (`addpt`, `subpt`, `maddpt`, `msubpt`), mostly wrong widths, illegal shifts, bad `sp/xzr` usage, or disallowed destination classes. It ensures CPA’s operand constraints are stricter than ordinary add/sub/madd.
