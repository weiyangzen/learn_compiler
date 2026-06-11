# Research: sources/bpf-next/tools/perf/util/cap.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cap.h`
- Purpose: small public header for capability support.
- Important symbols/config: fallback definitions for `CAP_SYSLOG`, `CAP_PERFMON`, `CAP_BPF`; prototype for `perf_cap__capable`.
- Dependencies: `<linux/capability.h>` and `<stdbool.h>`.
- Integration role: isolates newer capability IDs so older build environments can still compile perf.
- Risks: header only normalizes constant availability; runtime support still depends on kernel semantics.
- Study notes: the fallback IDs are ABI-relevant because perf may compile on old libc/kernel headers but target newer kernels.
