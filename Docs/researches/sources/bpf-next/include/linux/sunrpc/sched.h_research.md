# Research: sources/bpf-next/include/linux/sunrpc/sched.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/sched.h`
Purpose: core asynchronous task scheduler for kernel SUNRPC. Important symbols/config: `struct rpc_message`, `struct rpc_timeout`, `struct rpc_task`, `struct rpc_call_ops`, `struct rpc_wait_queue`, task flags (`RPC_TASK_*`), runstate bits, priorities, and queue/sleep/wake APIs. Dependencies/integration: this underpins nearly every client-side RPC operation and interacts with transports, auth refresh, workqueues, timers, and signal handling. Risks/study notes: task state transitions are dense and bit-driven; soft/hard timeout and retransmission policy is encoded in flags; callback/action ordering is central to correctness.
