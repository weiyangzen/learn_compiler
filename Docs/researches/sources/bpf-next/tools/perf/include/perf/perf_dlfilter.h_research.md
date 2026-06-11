# Research: sources/bpf-next/tools/perf/include/perf/perf_dlfilter.h

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/include/perf/perf_dlfilter.h`
Purpose: public C ABI for `perf --dlfilter` shared objects.

Important symbols/configuration:
- `PERF_DLFILTER_HAS_MACHINE_PID` advertises availability of `machine_pid`/`vcpu`.
- `struct perf_dlfilter_sample` is the core sample ABI passed to plugins.
- `struct perf_dlfilter_al` describes resolved symbol/address information; `priv` is explicitly internal/private.
- `struct perf_dlfilter_fns` is the callback table exposed by perf to plugins, including resolution helpers, attribute access, object-code reads, and `al_cleanup`.
- Declares optional plugin entrypoints: `start`, `stop`, `filter_event`, `filter_event_early`, `filter_description`.

Dependencies:
- Kernel perf UAPI (`linux/perf_event.h`) and Linux integer types.

Integration role:
- Contract between perf runtime and out-of-process-compiled plugin `.so` filters.

Risks:
- ABI stability matters; field ordering and size comments are part of compatibility design.
- Plugins must honor `size` fields and optional callback semantics.

Study notes:
- This header is the authoritative live ABI; the test plugins intentionally snapshot earlier revisions.
