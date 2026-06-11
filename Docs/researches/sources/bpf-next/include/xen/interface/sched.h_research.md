# Research: sources/bpf-next/include/xen/interface/sched.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/sched.h`
- Purpose: guest-visible scheduler hypercall ABI for yielding, blocking, shutdown, polling event channels, watchdogs, and pin override.
- Important symbols: `SCHEDOP_*`, structs `sched_shutdown`, `sched_poll`, `sched_remote_shutdown`, `sched_watchdog`, `sched_pin_override`, and shutdown reasons `SHUTDOWN_*`.
- Dependencies/integration: includes event channel types and is used with `__HYPERVISOR_sched_op`/`sched_op_compat`.
- Risks: suspend has extra calling-convention requirements on x86 PV guests (`RDX/EDX` start-info MFN). `SCHEDOP_pin_override` is restricted to hardware domain and cpupool membership.
- Study notes: comments are part of the ABI; they explain semantics that are not inferable from the structs alone.
