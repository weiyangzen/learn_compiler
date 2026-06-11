# Research: sources/bpf-next/kernel/locking/osq_lock.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/osq_lock.c`
- Purpose: implements optimistic spin queue locks, an MCS-like per-CPU queue used to serialize lock spinners for sleeping locks such as mutexes and rwsems.
- Important symbols/config: `struct optimistic_spin_node`, per-CPU `osq_node`, `encode_cpu()/decode_cpu()`, `osq_wait_next()`, `osq_lock()`, and `osq_unlock()`. Queue state is encoded in `optimistic_spin_queue.tail`.
- Dependencies: uses per-CPU storage, CPU IDs, atomic tail exchanges, `vcpu_is_preempted()`, and memory-barrier-heavy queue linking/unlinking.
- Integration role: provides a low-overhead “one active spinner” mechanism that mutex/rwsem optimistic spinning uses to prevent spinner stampedes.
- Risks: cancellation/unqueue logic is subtle; correctness depends on ordered updates of `prev`, `next`, and `tail`; single-node-per-CPU assumption requires preemption disabled and no interrupt-context use.
- Study notes: the comments around Step A/B/C in unqueue are the key invariant documentation; understand those before reading callers.
