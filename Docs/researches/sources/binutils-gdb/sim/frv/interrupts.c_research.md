# Research: sources/binutils-gdb/sim/frv/interrupts.c

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/interrupts.c`
Implements FR-V exception/interrupt queuing, prioritization, status-register population, and control transfer into handlers. It defines `frv_interrupt_table`, the global `frv_interrupt_state`, the `previous_vliw_pc` tracker, queue insertion helpers for every interrupt class, instruction-access validation, post-VLIW interrupt processing, exception-status register setup, and handler routines for break/program/software/external interrupts.

Important logic centers on ordered interrupt priority, with queue entries inserted in reverse priority so the highest priority is at the end. `frv_process_interrupts` first handles reset, then accumulates deferred NE flags, then performs writeback if no interrupt is pending, then dispatches through `handle_interrupt`. The exception register setup path is nuanced: `set_exception_status_registers`, `set_fp_exception_registers`, `set_isr_exception_fields`, and `check_for_compound_interrupt` encode architecture-specific ESR/EPCR/EAR/EDR/FQ/MSR behavior and distinguish precise vs imprecise exceptions.

Dependencies include CPU/VLIW state, register and memory helpers, cache passive reads for reset detection, write queue element inspection, and machine IDs from BFD. Integration role is critical: it converts local semantic faults and queued write outcomes into architecturally visible interrupt state and PC redirection. Risks are high because correctness depends on queue ordering, exact slot attribution, precise/imprecise writeback rules, and per-machine exception mapping differences such as FR550 preferring `illegal_instruction` or lacking FQ usage. Study note: follow queue creation sites together with writeback in `mloop.in` to understand when faults are recorded versus when control actually transfers.
