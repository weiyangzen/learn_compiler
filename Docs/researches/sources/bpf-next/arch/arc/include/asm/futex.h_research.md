# Research: sources/bpf-next/arch/arc/include/asm/futex.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/futex.h`
Implements in-user futex atomic ops and cmpxchg using either LL/SC or plain load/store with preemption disabled. It uses exception tables for fault recovery, wraps operations with `smp_mb()`, validates user pointers with `access_ok`, and returns old values through `oval`/`uval`. Integration role is futex syscall backend. Risks are subtle ordering/fault paths and dependence on disabling preemption in non-LLSC mode to preserve atomicity.
