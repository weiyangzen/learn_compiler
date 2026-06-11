# Research: sources/bpf-next/tools/perf/arch/arm64/util/arm-spe.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/arm-spe.c`
- Purpose: Arm SPE auxtrace recording backend for perf on arm64.
- Important symbols/config: CPU-map discovery, per-session metadata size/fill, default/sample-period selection, event setup, AUX buffer sizing, snapshot support, wrap detection (`arm_spe_buffer_has_wrapped()` / `arm_spe_find_snapshot()`), recorder init/default config.
- Dependencies: perf auxtrace/event/session/PMU infrastructure, sysfs PMU caps, CPUID helpers, page size, libc compat `reallocarray`.
- Integration role: configures SPE events, emits decoder metadata, manages full-trace vs snapshot buffer behavior, and tracks per-mmap wrap state.
- Risks/study notes: wrap detection heuristics rely on zero-filled fresh mmap pages and a 512-byte watermark; frequency-based sampling is explicitly rejected in favor of period-based configuration.
