# Research: sources/bpf-next/arch/loongarch/kernel/unwind_guess.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/unwind_guess.c`
- Wraps the generic guess unwinder as a selectable arch unwind backend.
- `unwind_start()` seeds state via `__unwind_start()` and skips one frame if the starting PC is not kernel text.
- `unwind_next_frame()` is just `default_next_frame()`, and `unwind_get_return_address()` delegates to `__unwind_get_return_address()`.
- Integration is via exported symbols used by stacktrace/trap code.
- Study note: this backend makes no attempt at reliability beyond “scan for plausible kernel PCs”.
