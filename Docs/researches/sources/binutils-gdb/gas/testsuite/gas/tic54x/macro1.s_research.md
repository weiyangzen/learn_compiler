# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/macro1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/macro1.s`
Purpose: negative-path companion to `macro.s` for subscripted substitution symbols. `ADDX` rejects non-immediate input by checking the first character against `"#"`, and invocation with `*AR1` should trigger `.emsg`. Integration role is macro error-path testing; risk is only diagnostic generation and string extraction via `:ABC(1):`.
