# Research: sources/bpf-next/include/linux/parport.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/parport.h`
Purpose: main parallel-port subsystem API covering low-level port ops, high-level device registration/claiming, IEEE1284 state, daisy-chain support, and bus integration. Important symbols include `struct parport_operations`, `struct pardevice`, `struct parport`, `struct parport_driver`, claim/release/yield APIs, and generic access macros that collapse to `parport_pc_*` when only PC hardware is configured. Dependencies span procfs, locking, device model, IRQs, semaphores, and `uapi/linux/parport.h`; integration role is a large shared ABI between architecture drivers, printer/storage adapters, and user interfaces like `ppdev`. Risks/study notes: ownership/preemption rules are central and easy to misuse, clone/mux ports have invalid fields by design, and compile-time PC specialization changes dispatch behavior.
