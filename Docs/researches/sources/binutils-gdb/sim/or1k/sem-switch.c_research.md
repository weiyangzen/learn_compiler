# Research: sources/binutils-gdb/sim/or1k/sem-switch.c

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/or1k/sem-switch.c`
Machine-generated CGEN semantic dispatcher for the OR1K simulator, using computed labels or switch cases to execute decoded instructions with minimal overhead. The visible body covers virtual control handlers (`INSN_X_*`), control-flow (`l.j`, `l.jal`, `l.bf`/`l.bnf`), traps/syscalls, SPR access, loads/stores including reservation-based atomic ops (`l.lwa`/`l.swa`), integer ALU/MAC/divide, condition-setting instructions, and single/double FPU ops via `CGEN_CPU_FPU(current_cpu)->ops`. It depends on `ARGBUF` field layouts, `SEM_*` branch macros, register/memory accessors like `GET_H_GPR`/`SETMEMUSI`, and OR1K helpers from the simulator core such as `or1k32bf_exception`, `or1k32bf_mfspr`, `or1k32bf_rfe`, and `or1k32bf_make_load_store_addr`. Key risks are that behavior is largely macro-driven and duplicated across fast/full modes, so semantic changes should be made in the CGEN source, not here; study branch-delay handling (`GET_H_SYS_CPUCFGR_ND`, `SEM_SKIP_INSN`) and atomic reservation invalidation paths because they are subtle and ABI-visible.
