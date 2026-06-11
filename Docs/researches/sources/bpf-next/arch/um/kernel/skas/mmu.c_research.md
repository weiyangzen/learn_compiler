# Research: sources/bpf-next/arch/um/kernel/skas/mmu.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/kernel/skas/mmu.c`
Purpose: initialize, track, and tear down UML mm contexts and reap crashed userspace helper children. Important symbols: `init_new_context()`, `destroy_context()`, `enter_turnstile()/exit_turnstile()`, `mm_list`, `mm_sigchld_irq()`, `init_child_tracking()`, static assert on `struct stub_data` size. Dependencies: host child creation `start_userspace()`, host kill/close/reap functions, stub-data futex fields, `request_irq(SIGCHLD_IRQ, ...)`, and `using_seccomp`. Integration role: every guest `mm_struct` gets a host-side stub stack/process plus locking (`turnstile`, `sync_tlb_lock`) used by syscall/TLB code. Risks/study notes: PID validation in `destroy_context()` prevents catastrophic `kill(0)`/`kill(1)` mistakes; seccomp mode child death sets `pid=-1` and wakes waiters, so later code must treat negative PIDs as fatal.
