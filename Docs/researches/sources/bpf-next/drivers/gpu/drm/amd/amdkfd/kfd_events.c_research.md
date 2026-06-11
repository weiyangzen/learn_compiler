# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_events.c

Source group: `group-001370-222100209a5e`
Grouped report: `Docs/researches/groups/group-001370-222100209a5e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_events.c`
- Purpose: KFD event subsystem for signal/debug/memory/hardware-exception events, including event ID allocation, signal-page management, waits, CRIU checkpoint/restore, and interrupt-driven signaling.
- Important symbols: `kfd_event_init_process`, `kfd_event_free_process`, `kfd_event_create/destroy`, `kfd_wait_on_events`, `kfd_event_mmap`, `kfd_signal_event_interrupt`, `kfd_signal_vm_fault_event`, `kfd_signal_reset_event`, `kfd_signal_poison_consumed_event`, `kfd_signal_process_terminate_event`, and CRIU helpers `kfd_criu_restore_event` / `kfd_criu_checkpoint_events`.
- Dependencies/configuration: uses `idr`, `RCU`, wait queues, user mappings, Linux signals (`SIGSEGV`, `SIGTERM`, `SIGBUS`), and KFD process lookup/refcount helpers. Signal events are backed by a per-process signal page and use slot values in shared memory as interrupt-visible mailboxes.
- Integration role: connects GPU interrupts and reset/fault paths to userspace-visible waitable objects. The queue/debug subsystem also relies on it for exception delivery.
- Risks: concurrency is subtle: `event_mutex`, per-event `spinlock_t`, RCU lookups, and waiter lifetime all interleave. Auto-reset behavior is partially undone on `-ERESTARTSYS`, which is correct but easy to break. Partial-ID interrupt lookup can fall back to an exhaustive scan, so mailbox correctness matters for performance and correctness.
- Study notes: reserve event ID 0 is intentional; it absorbs bogus “no context” signals. The wait path is worth studying for lost-wakeup avoidance via `TASK_INTERRUPTIBLE` before condition recheck.
