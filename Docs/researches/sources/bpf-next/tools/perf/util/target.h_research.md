# Research: sources/bpf-next/tools/perf/util/target.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/target.h`
Defines `struct target`, the central capture-target description used by perf record/top style code: pid/tid/cpu selectors, BPF selector, inheritance, mmap/per-thread/per-cpu knobs, and delayed start. Inline helpers encode common policy decisions such as “has task/cpu”, `target__enable_on_exec()`, and `target__uses_dummy_map()`, so this header carries behavior, not just data. Main integration points are `target__validate()`, `parse_uid()`, and `target__strerror()` implemented elsewhere; key risk is conflicting selector combinations, reflected in the custom negative `target_errno` namespace.
