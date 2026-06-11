# Research: sources/bpf-next/kernel/locking/rtmutex_common.h

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/rtmutex_common.h`
- Purpose: shared internal data structures and helper APIs for rtmutex core, futex PI support, and RT lock wake queues.
- Important symbols/config: `struct rt_waiter_node`, `struct rt_mutex_waiter`, `struct rt_wake_q_head`, `DEFINE_RT_WAKE_Q`, waiter-tree helpers `rt_mutex_has_waiters()`, `rt_mutex_waiter_is_top_waiter()`, `rt_mutex_top_waiter()`, task PI helpers, `enum rtmutex_chainwalk`, `__rt_mutex_base_init()`, and debug waiter init/free helpers.
- Dependencies: depends on `linux/rtmutex.h`, RB trees, wake queues, and `CONFIG_RT_MUTEXES`.
- Integration role: defines the two-tree waiter model: one RB tree on the lock and another on the owner task for PI propagation.
- Risks: helper contracts depend on specific locks being held (`wait_lock`, `pi_lock`); misuse outside those critical sections would corrupt waiter ordering or PI state.
- Study notes: this header gives the minimal model for reading `rtmutex.c`: each waiter has one lock-order node and one owner-PI node.
