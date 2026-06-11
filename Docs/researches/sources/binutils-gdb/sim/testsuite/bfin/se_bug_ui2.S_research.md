# Research: sources/binutils-gdb/sim/testsuite/bfin/se_bug_ui2.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_bug_ui2.S`
This is a reduced variant of `se_bug_ui.S` that removes the three `0x41FD..0x41FF` entries and expects `R5 == 17`. Handler, bootstrap, and dependency structure are identical: `XHANDLE` accepts EXCAUSE `0x21` or `0x22`, skips the 16-bit offending word via `RETX += 2`, and counts in `R5`. Integration role is as a narrower regression focusing on the later `0x9040..0x9180` set; study risk is that any decoder change collapsing `0x21` vs `0x22` behavior would still pass unless the count changes.
