# Research: sources/binutils-gdb/gas/testsuite/gas/i386/vp2intersect-warn.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/vp2intersect-warn.s`
Uses odd-numbered destination mask registers (`%k1/%k3/...`) to trigger warnings on `vp2intersectd/q`; role is semantic warning coverage beyond syntax acceptance; risk is warning generation drifting from policy.
