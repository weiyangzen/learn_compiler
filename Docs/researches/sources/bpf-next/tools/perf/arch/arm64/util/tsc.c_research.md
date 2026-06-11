# Research: sources/bpf-next/tools/perf/arch/arm64/util/tsc.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/util/tsc.c`
- Purpose: arm64 timestamp-counter implementation using virtual counter register.
- Important symbols: `rdtsc()`.
- Dependencies: inline asm `mrs cntvct_el0`, common `util/tsc.h`.
- Integration role: time/reference source for auxtrace recorders like HiSilicon PTT.
- Risks/study notes: comment notes counter may be narrower than 64 bits on older ARMv8 revisions despite `u64` return.
