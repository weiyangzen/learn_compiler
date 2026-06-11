# Research: sources/binutils-gdb/gas/testsuite/gas/i386/reg-bad.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/reg-bad.s`
Negative test for invalid register names inside `lea` addressing expressions; there are no symbols besides implicit text; depends on register-token validation in memory operands; integration role is rejecting bogus `%xxx`-style names early; study note: both base and index positions are covered.
