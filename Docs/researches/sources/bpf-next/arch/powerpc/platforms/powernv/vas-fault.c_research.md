# Research: sources/bpf-next/arch/powerpc/platforms/powernv/vas-fault.c

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/vas-fault.c`
Purpose: handles NX fault-window interrupts by draining the fault FIFO, invalidating consumed CRBs, updating user CSBs, and returning credits to fault/send windows. Key symbols are `VAS_FAULT_WIN_FIFO_SIZE`, `vas_fault_handler()`, `vas_fault_thread_fn()`, and `vas_setup_fault_window()`.

Dependencies/integration: tightly coupled to CRB layout, fault-window credit accounting, `vas_pswid_to_window()`, and IRQ threading set up in `vas.c`. Risks are concurrency and recovery: FIFO progress is guarded only by `fifo_in_progress` plus a spinlock, bad PSWID decoding is treated as unexpected, and fault processing assumes window lifetime/credit invariants hold.
