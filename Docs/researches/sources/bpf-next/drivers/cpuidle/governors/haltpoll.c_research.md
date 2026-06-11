# Research: sources/bpf-next/drivers/cpuidle/governors/haltpoll.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/governors/haltpoll.c`
- Purpose: Specialized governor for virtualized environments that alternates between polling and halting, adapting per-CPU poll windows based on observed block times.
- Important symbols/config: tunables `guest_halt_poll_ns`, `guest_halt_poll_shrink`, `guest_halt_poll_grow`, `guest_halt_poll_grow_start`, `guest_halt_poll_allow_shrink`; `haltpoll_select()` chooses state 0/1 and never stops the tick.
- Dependencies: KVM paravirt detection (`kvm_para_available()`), cpuidle latency requirement, polling-state bookkeeping in `cpuidle_device`.
- Integration role: registers only when KVM paravirt is available; expects a driver where state 0 is polling and state 1 is halt-like.
- Risks/study notes: adaptation is entirely residency-driven and only updates after non-poll entries; module params directly alter governor aggressiveness.
