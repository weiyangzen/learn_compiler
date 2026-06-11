# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sse-check-none.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse-check-none.s`
Sets `.sse_check none` before including `sse-check.s`; key configuration is the directive, not the instruction text; role is verifying suppression of feature diagnostics; risk is directive scope leaking or being ignored.
