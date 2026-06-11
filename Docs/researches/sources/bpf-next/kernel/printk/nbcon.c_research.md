# Research: sources/bpf-next/kernel/printk/nbcon.c

Source group: `group-003925-f2082893e5d8`
Grouped report: `Docs/researches/groups/group-003925-f2082893e5d8_research.md`

## `sources/bpf-next/kernel/printk/nbcon.c`
- Purpose: implements “nbcon” console printing, a non-`console_lock` path for consoles that support explicit ownership, priority handover, and optional threaded/atomic writers.
- Core state model:
  - Console ownership lives in `console->nbcon_state`, manipulated only via atomic cmpxchg helpers.
  - State tracks `prio`, owner `cpu`, waiting `req_prio`, `unsafe`, and `unsafe_takeover`.
  - Sequence tracking is separate in `console->nbcon_seq`, translated to/from ringbuffer sequence space by `nbcon_seq_read()` and `nbcon_seq_force()`.
- Acquire/release logic is the heart of the file:
  - `nbcon_context_try_acquire_direct()` acquires when safe and higher priority.
  - `nbcon_context_try_acquire_handover()` requests friendly release when the current owner is in an unsafe region.
  - `nbcon_context_try_acquire_hostile()` allows panic-only unsafe takeover.
  - `nbcon_context_release()` drops ownership; `nbcon_context_can_proceed()` detects loss or requested handover.
- Unsafe-region API exported to drivers:
  - `nbcon_can_proceed()`, `nbcon_enter_unsafe()`, `nbcon_exit_unsafe()`, `nbcon_reacquire_nobuf()`.
  - These APIs acknowledge that driver callbacks may lose ownership mid-write and must be able to abort or reacquire safely.
- Message emission path:
  - `nbcon_emit_next_record()` reads and formats the next ringbuffer record via `printk_get_next_message()`, prepends dropped/replay markers when needed, invokes either `write_atomic()` or `write_thread()`, then updates dropped count and sequence in an unsafe section.
  - `nbcon_emit_one()` wraps acquisition plus one-record emission.
- Threading/offload:
  - Each nbcon console can get a dedicated `pr/<name><idx>` kthread created by `nbcon_kthread_create()`.
  - `nbcon_kthread_should_wakeup()`, `nbcon_kthread_func()`, irq_work wakeups, and `nbcon_kthreads_wake()` implement deferred normal-priority printing.
- Panic/emergency handling:
  - Per-CPU emergency nesting and global `nbcon_cpu_emergency_cnt` suppress thread printing and raise default priority to `NBCON_PRIO_EMERGENCY`.
  - `nbcon_atomic_flush_pending()` flushes all usable nbcon consoles synchronously up to a stop sequence.
  - `nbcon_atomic_flush_unsafe()` temporarily enables panic-only unsafe takeover for final best-effort flushing.
- Registration lifecycle:
  - `nbcon_alloc()` validates mandatory callbacks, initializes wait/irq_work/state/seq/buffers, and may start printer threads.
  - `nbcon_free()` stops threads, resets state, and frees per-console buffers for non-boot consoles.
  - `nbcon_device_try_acquire()` / `nbcon_device_release()` let non-printing driver operations synchronize against atomic printing.
- Dependencies: `internal.h`, `printk_ringbuffer.h`, console SRCU/flags, panic/kdb/preemption APIs, per-CPU state, irq_work, rcuwait, and driver-provided `device_lock`, `device_unlock`, `write_thread`, optionally `write_atomic`.
- Risks/study notes:
  - This file is concurrency-dense and correctness depends on subtle memory-ordering comments and ownership invariants.
  - Drivers must honor the contract that losing ownership invalidates the buffer and may require cleanup via reacquire APIs.
  - `unsafe_takeover` permanently poisons safe ownership assumptions until reinit, which is easy to miss when reasoning about later transitions.
