# Research: sources/bpf-next/arch/s390/kernel/traps.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/traps.c`
- Main s390 program-check and trap handling implementation for user and kernel faults, including illegal ops, FP/vector exceptions, monitor events, PER traps, and guest-fault short-circuiting.
- `do_report_trap()`/`do_trap()` centralize signal-vs-kernel-die behavior; `get_trap_ip()` reconstructs the faulting user address from PSW/int-code or transactional trap data.
- `illegal_op()` distinguishes breakpoints, uprobes, and genuine SIGILL; `data_exception()` and `vector_exception()` decode FPC-derived causes; `monitor_event_exception()` integrates BUG/WARN infrastructure.
- `__do_pgm_check()` copies lowcore fault state into `pt_regs`, handles guest-fault handoff to KVM, updates timers on user entry, processes PER, enables IRQ state, and dispatches through `pgm_check_table[128]`.
- `trap_init()` enables machine-check bits in lowcore new-PSWs and validates monitor-call support.
- Risks/study notes: trap code is tightly coupled to entry.S/lowcore layout; PER and guest-fault paths are special cases worth studying first; `pgm_check_table` is the authoritative mapping from program-interruption code to handler.
