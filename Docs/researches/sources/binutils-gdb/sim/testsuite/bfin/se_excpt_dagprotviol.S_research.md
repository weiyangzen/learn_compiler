# Research: sources/binutils-gdb/sim/testsuite/bfin/se_excpt_dagprotviol.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_excpt_dagprotviol.S`
Purpose: verifies priority/interaction between `EXCPT 2` and a subsequent DAG misaligned load from `P1 + 1`. `BEGIN` executes `EXCPT 2` followed by `R2 = [P1]`; `XHANDLE` distinguishes EXCAUSE `0x02` and `0x24`, sets `R5 = 1` on the first, then shifts it left on the second, yielding `CHECKREG(r5, 2)` if both were seen in order and the misaligned instruction was skipped via `RETX += 2`. Dependencies are the generic interrupt macros; study note is that the test is explicitly in user mode because the supervisor jump is commented out.
