# Research: sources/binutils-gdb/sim/lm32/traps.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/lm32/traps.c`
LM32 exception, syscall, branch-return, CSR-write, and memory-fault handling. `lm32bf_divu_insn`/`lm32bf_modu_insn` either compute results or convert divide-by-zero into `SIM_SIGFPE`/architectural exception-vector branches; `lm32bf_break_insn` and `lm32bf_scall_insn` similarly choose between host stop/syscall emulation and guest exception delivery depending on `STATE_ENVIRONMENT`; `lm32bf_b_insn` restores interrupt-enable state when branching via exception-return registers 30/31; `lm32bf_wcsr_insn` gives `LM32_CSR_IP` write-one-to-clear semantics. `lm32_core_signal` maps unmapped/unaligned accesses into LM32 exception state updates plus simulator halt. Risk/study note: this file is where architectural behavior diverges by environment, so debugging OS-vs-bare-metal mismatches starts here.
