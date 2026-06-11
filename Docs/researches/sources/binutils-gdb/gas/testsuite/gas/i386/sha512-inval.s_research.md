# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sha512-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sha512-inval.s`
Negative test marking illegal SHA512 memory-source forms for `vsha512msg1/msg2/rnds2`; role is semantic operand validation for newer crypto instructions; risk is accidentally accepting memory where only register sources are allowed.
