# Research: sources/binutils-gdb/gas/testsuite/gas/cris/tls-err-3.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/tls-err-3.s`
Purpose: mode-mismatch test ensuring PIC-only TLS suffixes are rejected in non-PIC assembly. `GDGOTREL`, `DTPREL`, and `TPOFFGOT` are all expected to trigger operand errors. Study note: complements size checks with mode checks.
