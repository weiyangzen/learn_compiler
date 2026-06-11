# Research: sources/bpf-next/tools/perf/trace/beauty/beauty.h

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/beauty.h`
Purpose: central interface for syscall-argument beautification, defining string-array helpers, the `syscall_arg`/`augmented_arg` data model, and the exported formatter/parser function prototypes. Important symbols are `struct strarray`, `struct strarrays`, `DEFINE_STRARRAY*` macros, `struct syscall_arg`, mask/show-prefix semantics, and many `SCA_*`/`STUL_*` aliases. Integration role: shared contract across all `trace/beauty/*.c` formatters and augmented-argument decoding paths; risk/study note is that `arg->mask`, `arg->augmented`, and `show_string_prefix` are stateful cross-formatter mechanisms, so individual formatters can affect later argument rendering.
