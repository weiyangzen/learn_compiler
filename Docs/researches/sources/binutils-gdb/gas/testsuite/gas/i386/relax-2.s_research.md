# Research: sources/binutils-gdb/gas/testsuite/gas/i386/relax-2.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/relax-2.s`
Same idea as `relax-1.s`, but for conditional `jne`; `.LBB0_43` is the branch target and `.fill` sizes are tuned to threshold behavior; role is conditional-branch relaxation coverage; risk is boundary instability when alignment padding changes.
