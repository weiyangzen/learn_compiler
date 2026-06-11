# Research: sources/bpf-next/include/linux/uprobes.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/uprobes.h`
Purpose: kernel API for user-space probes and return probes, including task state while singlestepping and arch hooks for trap handling. Important symbols include `struct uprobe_consumer`, `UPROBE_HANDLER_REMOVE/IGNORE`, `MAX_URETPROBE_DEPTH`, `struct hprobe` hybrid lifetime model, `struct uprobe_task`, `struct return_instance`, registration/apply/unregister APIs, mmap/fork notifications, and many arch callbacks under `CONFIG_UPROBES`. Dependencies are heavy: MM, timers, seqlocks, rbtree, waitqueues, `asm/uprobes.h`; integration spans tracing, perf, debuggers, and executable page patching. Risks/study notes: lifetime handling around `hprobe` is complex and race-sensitive, return-probe nesting depth is bounded, and the `!CONFIG_UPROBES` branch intentionally stubs most functionality to `-ENOSYS` or no-op.
