# Research: sources/bpf-next/samples/kprobes/kretprobe_example.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kprobes/kretprobe_example.c`
- Purpose: return-probe sample that measures a function’s execution time and return value.
- Key symbols: module param `func`; per-instance `struct my_data { ktime_t entry_stamp; }`; `entry_handler()` timestamps non-kernel-thread calls; `ret_handler()` uses `regs_return_value(regs)` and `ktime_to_ns()`.
- Dependencies/integration: uses `struct kretprobe`, `register_kretprobe()`, and `NOKPROBE_SYMBOL` annotations on handlers.
- Risks/study notes: `maxactive = 20` caps concurrent instances, and `nmissed` is reported on unload; duration can be zero on coarse clocks, as the comment notes.
