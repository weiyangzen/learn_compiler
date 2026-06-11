# Research: sources/bpf-next/kernel/trace/fgraph.c

Source group: `group-003942-4dd85384ef03`
Grouped report: `Docs/researches/groups/group-003942-4dd85384ef03_research.md`

## `sources/bpf-next/kernel/trace/fgraph.c`
Purpose: implements function graph tracing core, including the per-task shadow return stack, entry/return dispatch, multi-consumer `fgraph_ops` management, and direct-call optimization.

Important symbols/configuration:
- Shadow-stack encoding:
  - `SHADOW_STACK_SIZE`, `SHADOW_STACK_OFFSET`, `SHADOW_STACK_MAX_OFFSET`.
  - Metadata word layout uses `FGRAPH_FRAME_OFFSET_*`, `FGRAPH_TYPE_*`, `FGRAPH_INDEX_*`, `FGRAPH_DATA_*`.
  - Supports three word types: reserved, bitmap, and per-`fgraph_ops` data.
- Core stack/data helpers:
  - `fgraph_reserve_data()`, `fgraph_retrieve_data()`, `fgraph_retrieve_parent_data()`, `fgraph_get_task_var()`.
  - `get_ret_stack()` walks the encoded shadow stack backwards.
- Entry/return runtime:
  - `function_graph_enter_regs()` pushes a frame, calls all active `fgraph_ops`, and records a callback bitmap.
  - `__ftrace_return_to_handler()` pops the frame, dispatches return callbacks, and restores the original return address.
  - `ftrace_graph_stop()` permanently disables graph tracing via `kill_ftrace_graph`.
- Registration/state:
  - `fgraph_array[FGRAPH_ARRAY_SIZE]` and `fgraph_lru_*` manage up to 16 active indices.
  - `register_ftrace_graph()` / `unregister_ftrace_graph()` allocate indices, toggle direct/static-call mode, initialize stacks, and manage PM/sched-switch hooks.
  - `ftrace_graph_enable_direct()` / `ftrace_graph_disable_direct()` switch between single-direct-callback fast path and generic bitmap iteration.

Dependencies and integration role:
- Depends on ftrace, static calls/keys, task_struct shadow-stack fields (`ret_stack`, `curr_ret_stack`, `curr_ret_depth`), task list walking, CPU hotplug, PM notifier, and the sched-switch tracepoint.
- Provides the substrate used by higher-level consumers such as `fprobe` and general function-graph tracers to receive entry/return callbacks with per-task state.

Risks:
- Shadow-stack correctness is concurrency-sensitive; code uses barriers and careful update ordering so unwinders/interrupts never see impossible offsets.
- Overflow/stack exhaustion returns `-EBUSY` and increments `trace_overrun`; corrupted offsets or frame-pointer mismatch trigger `ftrace_graph_stop()` and may force panic paths.
- The direct-call optimization changes behavior when exactly one graph consumer exists; registration/unregistration sequencing must keep static-call targets coherent.
- `fgraph_reserve_data()` allows only one reservation path per entry callback chain position; misuse by consumers would corrupt return-time decoding.

Study notes:
- The first large comment is essential: it explains the custom shadow-stack encoding and how callback bitmaps and stored data coexist.
- Read registration and runtime together: `fgraph_ops::idx` is the key that ties bitmap bits, task vars, and reserved data back to a specific consumer.
- `ftrace_graph_ret_addr()` and related helpers show how unwinders recover original return addresses from graph-instrumented stacks.
