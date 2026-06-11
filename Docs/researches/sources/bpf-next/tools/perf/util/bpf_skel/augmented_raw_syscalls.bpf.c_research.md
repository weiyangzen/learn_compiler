# Research: sources/bpf-next/tools/perf/util/bpf_skel/augmented_raw_syscalls.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/augmented_raw_syscalls.bpf.c`
- Purpose: BPF-side augmentation of raw syscall enter/exit events by copying pointed-to user data into perf output records for `perf trace`.
- Important symbols/config: perf output map `__augmented_syscalls__`, tail-call program arrays `syscalls_sys_enter/exit`, temp payload maps, `beauty_map_enter`, PID filter map, `augment_sys_enter()`, many syscall-specific augmenters (`open`, `rename`, `perf_event_open`, `nanosleep`, etc.).
- Dependencies/integration: paired with `bpf_trace_augment.c`; depends on `vmlinux.h`, raw syscall tracepoints, tail calls, and userspace supplying beauty metadata and output-map FDs.
- Risks: verifier-sensitive pointer arithmetic and payload sizing; several sections return `1` to fall back to unaugmented output on failure, so correctness degrades silently; manual layout/alignment logic is fragile.
- Study notes: there are effectively two augmentation paths: hardcoded syscall-specific tail-call programs and generic beauty-map-driven augmentation.
