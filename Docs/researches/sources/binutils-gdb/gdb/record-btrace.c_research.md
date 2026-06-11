# Research: sources/binutils-gdb/gdb/record-btrace.c

Source group: `group-000345-355d4bc9280d`
Grouped report: `Docs/researches/groups/group-000345-355d4bc9280d_research.md`

## `sources/binutils-gdb/gdb/record-btrace.c`
- Purpose: record/replay target layer for branch tracing (BTS / Intel PT). It enables branch trace collection, presents instruction/call history, and implements replay over recorded control flow.
- Important symbols/config: `record_btrace_target`; global config `record_btrace_conf`; replay memory policy `replay_memory_access` (`read-only` or `read-write`); CPU decode override state `record_btrace_cpu_state` / `record_btrace_cpu`; async handler `record_btrace_async_inferior_event_handler`; command trees under `record btrace`, `set/show record btrace`.
- Key implementation points: `record_btrace_push_target` pushes the target and installs new-thread auto-enable behavior; `record_btrace_target_open` enables tracing per thread; `info_record`, `insn_history*`, and `call_history*` fetch and format trace data; replay state is held per-thread in `tp->btrace.replay`; during replay, register fetch is mostly synthetic and only reliably supplies PC; `resume`/`wait` implement forward/reverse stepping by moving branch-trace iterators rather than the live inferior; custom unwinders (`record_btrace_frame_unwind`, `record_btrace_tailcall_frame_unwind`) reconstruct call history frames from trace functions, not stack memory.
- Dependencies/integration: depends on generic record framework, btrace decode/fetch APIs, thread/inferior infrastructure, async event loop, disassembler/UI, frame unwinding, breakpoint checks, and interpreter notifications (`interps_notify_record_changed`).
- Risks: replay uses live memory, not recorded data, so writes are blocked by policy and most memory reads are restricted; unwinding is intentionally partial/unavailable for non-PC registers; replay state, async notification, and per-thread move flags (`BTHR_*`) are complex and easy to desynchronize; AUX trace entries and gaps require special-case stepping/display.
- Study notes: read in layers: configuration/CLI, target open/close, history printers, replay engine (`record_btrace_start_replaying`, `resume`, `wait`, single-step helpers), then unwinders. The core invariant is that branch trace reconstructs control flow only, not full architectural state.
