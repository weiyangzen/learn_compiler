# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/sve.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/sve.json`
Monaka’s SVE file is extensive, covering retired/speculative SIMD/SVE instruction counts, integer/FP/non-FP mixes, permutes, predicate generation, MOVPRFX subtypes, load/store/prefetch families, reductions, fixed/scalable precision op counts, and integer dot/MMLA events. It is entirely architected-name based, so its value is in exposing broad ARMv9/SVE compatibility rather than custom encodings. Risks are the usual SVE ones: many counters are lane- or predicate-sensitive, not one-count-per-instruction.
