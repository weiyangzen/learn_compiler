# Research: sources/binutils-gdb/sim/testsuite/bfin/se_cc_kill.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_cc_kill.S`
This is a focused regression for six forms of `CC = <status-bit>` (`AZ`, `AN`, `AC0`, `AV0`, `AV1`, `AQ`) when the write should be killed in WB by an immediately preceding `EXCPT 3`. The file only sets up the environment and executes the six patterns in `MAIN_CODE`, with no custom exception logic beyond a trivial `EXC_ISR : RTX;`, so passing means the killed writes do not corrupt control flow or raise unintended failures. Study note: because there are no explicit `CHECKREG` assertions, coverage is “survive to `dbg_pass`” rather than value-level validation.
