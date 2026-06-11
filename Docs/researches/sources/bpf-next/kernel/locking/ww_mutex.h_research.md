# Research: sources/bpf-next/kernel/locking/ww_mutex.h

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/locking/ww_mutex.h`
- Purpose: shared internal helpers implementing waiter ordering, ownership inspection, wound/wait-die policy checks, and fastpath context attachment for `ww_mutex`.
- Important symbols: abstraction macros `MUTEX`, `MUTEX_WAITER`, `WAIT_LOCK`; waiter walkers `__ww_waiter_first/next/prev/last`; policy helpers `__ww_ctx_less()`, `__ww_mutex_die()`, `__ww_mutex_wound()`, `__ww_mutex_check_kill()`, `__ww_mutex_add_waiter()`, `ww_mutex_set_context_fastpath()`, `__ww_mutex_unlock()`.
- Configuration split: `#ifndef WW_RT` maps to regular `mutex` wait lists; `#else` maps to `rt_mutex` waiter RB trees and different owner/waiter semantics.
- Dependencies/integration: tightly coupled to underlying mutex/rtmutex internals, lockdep, wake queues, and `ww_acquire_ctx` state (`stamp`, `acquired`, `wounded`, `contending_lock`, `is_wait_die`).
- Risks/study notes: correctness hinges on memory barriers around `ww->ctx` and waiter visibility, plus strict ordering assumptions that a wait list never mixes wait-die and wound-wait classes. This file is the policy core for deadlock avoidance semantics.
