# Research: sources/bpftrace/src/async_action.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/async_action.h`
- Purpose: declares async action ID space and the runtime handler interface.
- Important symbols: `enum class AsyncAction` with reserved numeric ranges for `printf`, `syscall`, `cat`; class `AsyncHandlers`.
- Dependencies: `BPFtrace`, `output::Output`, async event type layouts.
- Integration role: numeric IDs act like a wire protocol between BPF-side codegen and userspace dispatch.
- Risks: enum ranges are ABI-sensitive; comments show reserved blocks that codegen/runtime must keep aligned.
