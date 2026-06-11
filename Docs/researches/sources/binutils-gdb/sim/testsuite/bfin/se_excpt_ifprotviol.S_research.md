# Research: sources/binutils-gdb/sim/testsuite/bfin/se_excpt_ifprotviol.S

Source group: `group-000657-3685169c0659`
Grouped report: `Docs/researches/groups/group-000657-3685169c0659_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_excpt_ifprotviol.S`
This is the same flag-based priority pattern as the DAG test, but against illegal supervisor-resource use. `BEGIN` executes `EXCPT 2` then `RAISE 15` in user mode; `XHANDLE` accepts EXCAUSE `0x02` first and `0x2E` (“Illegal Use Supervisor Resource”) second, setting/transforming `R5` so `CHECKREG(r5, 2)` proves both events happened with the expected handler fixup (`RETX += 2`). Study note: because `I15HANDLE` is inert, the key behavior is exception classification rather than interrupt delivery.
