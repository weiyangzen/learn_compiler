# Research: sources/binutils-gdb/sim/testsuite/bfin/se_popkill.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_popkill.S`
Purpose: exception test for “killed” pops into privileged system registers during writeback. The IVG15 handler performs a long series of `EXCPT n; SYSREG = [SP++]` patterns to ensure faulting writes do not commit incorrectly.

Important symbols/configuration: reset additionally programs a data CPLB using `WR_MMR(DCPLB_DATA0/DCPLB_ADDR0/DMEM_CONTROL, DATA_ADDR_n, ...)`, then raises IVG15. `IGV15_ISR` seeds many sysregs from `R7`, then for each target sysreg (`ASTAT`, `RETS`, `LC0`, `LT0`, `LB0`, `LC1`, `LB1`, `LT1`, `CYCLES`, `CYCLES2`, `SYSCFG`, `RETI`, `RETX`, `RETN`, `RETE`) triggers an exception immediately before popping from the stack into that register. `EXC_ISR` advances `RETX` by 8 to skip the faulting sequence.

Dependencies: relies on `mmrs.inc`/`symtable.inc` for CPLB constants and memory-symbol data values, plus the standard operating test harness. The memory sections place stack and backing data in separate test memory regions.

Integration role: high-value simulator conformance test for exception kill semantics on privileged register writes and stack-pop destination hazards. It also touches CPLB/MMR support because data memory translation is enabled before the test runs.

Risks: there are no explicit `CHECKREG` validations of surviving sysreg contents. The test assumes the exception offset fixup (`RETX += 8`) matches each faulting instruction bundle size; a decode-width mismatch would derail flow.

Study notes: the CPLB setup is not incidental; it ensures the stack/data accesses happen under configured data-memory protection state while the pop-kill cases run.
