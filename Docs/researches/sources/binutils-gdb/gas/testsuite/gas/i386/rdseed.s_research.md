# Research: sources/binutils-gdb/gas/testsuite/gas/i386/rdseed.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/rdseed.s`
Validates `rdseed` forms over 16/32-bit GPRs across syntax modes; key detail is that AT&T uses `%ax/%eax` while Intel uses `bx/ebx`, so the file tests width handling independently of a single register name; role is opcode/operand acceptance; risk is uneven register-class validation.
