# Research: sources/bpf-next/kernel/futex/futex.h

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/futex/futex.h`
- Purpose: shared internal futex interface and core data structures for the futex implementation units.
- Important symbols/config: flag encoding (`FLAGS_*`, `futex_to_flags()`, `futex2_to_flags()`), validation helpers (`futex_flags_valid()`, `futex_validate_input()`), main structs (`futex_hash_bucket`, `futex_pi_state`, `futex_q`, `futex_vector`), queue helpers (`futex_queue()`, waiter counters), lock-order helpers (`double_lock_hb()` / `double_unlock_hb()`), and extern declarations for all subsystem entry points.
- Dependencies: public UAPI `<linux/futex.h>`, rtmutex, wake_q, compat/uaccess, cleanup macros, optional `CONFIG_PREEMPT_RT` rcuwait support, and arch futex atomics from `<asm/futex.h>`.
- Integration role: this is the contract between `core.c`, `waitwake.c`, `pi.c`, `requeue.c`, and `syscalls.c`. It encodes the futex-internal state machine in shared types such as `futex_q` and `futex_pi_state`.
- Risks: tiny helper semantics matter. `futex_hb_waiters_inc/dec/pending()` carry the memory-ordering contract that prevents lost wakeups; `futex_q` wake/unqueue conventions are relied on across files; wrong flag validation would mis-handle futex2 ABI.
- Study notes: learn `futex_q` fields and the waiter-counter barrier comments first; they explain most later locking behavior. The `DEFINE_CLASS` wrappers for `hb` and `private_hash` are also important for following scoped cleanup patterns in the `.c` files.
