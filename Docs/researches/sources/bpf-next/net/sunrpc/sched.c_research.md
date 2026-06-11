# Research: sources/bpf-next/net/sunrpc/sched.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/sched.c`
- **Purpose:** Core RPC task scheduler/state machine for synchronous and asynchronous client RPC work, including waitqueues, timers, task execution, and task/buffer memory pools.
- **Important symbols:** `rpc_sleep_on*`, `rpc_wake_up*`, `rpc_execute`, `__rpc_execute`, `rpc_prepare_task`, `rpc_exit_task`, `rpc_new_task`, `rpc_put_task`, `rpc_malloc`, `rpc_free`, `rpc_init_mempool`, `rpc_destroy_mempool`, plus workqueues `rpciod_workqueue` and `xprtiod_workqueue`.
- **Execution model:** Tasks transition through callback/action functions in `tk_action`/`tk_callback`; sleep state is represented with `RPC_TASK_QUEUED`, run state with `RPC_TASK_RUNNING`, completion with `RPC_TASK_ACTIVE`. Async tasks are re-queued on workqueues; sync tasks block on bits.
- **Dependencies/integration:** Central dependency for most client-side SunRPC code. Waitqueues back transport binding and timer-based retries; `rpc_count_iostats` and tracepoints are wired into task completion; `xprt_release` and client refs are released here.
- **Concurrency/risk points:** Correctness depends on ordering between queued/running bits, queue locks, timer list operations, and lockless state checks. The comments around `rpc_make_runnable` and `__rpc_execute` are important because dereferencing a task after clearing running can race with final free.
- **Memory behavior:** Small request buffers/tasks use slab+mempool fallback to keep async progress under pressure; workers may switch to `PF_MEMALLOC` when the transport lock holder or swapper path needs it.
- **Study notes:** The best entry points are `rpc_execute` for the high-level flow and `rpc_sleep_on_timeout` / `rpc_wake_up_status` for queue semantics.
