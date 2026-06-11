# Research: sources/bpf-next/tools/include/uapi/asm/bpf_perf_event.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm/bpf_perf_event.h`
- Purpose: arch-dispatch wrapper for `bpf_perf_event.h`.
- Important symbols: preprocessor routing for `aarch64`, `arc`, `s390`, `riscv`, `loongarch`, else generic.
- Dependencies: per-arch BPF perf-event headers or `<uapi/asm-generic/bpf_perf_event.h>`.
- Integration role: selects the correct register ABI aliasing for BPF/perf tooling.
- Risks/study notes: architecture detection is purely macro-based; missing a target macro means generic fallback.
