# Research: sources/bpf-next/tools/perf/arch/arm/tests/regs_load.S

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/tests/regs_load.S`
- Purpose: ARM assembly helper capturing current register state into a `u64` array for tests.
- Important symbols: `perf_regs_load`.
- Dependencies: ARM calling convention, `linux/linkage.h`, offsets matching `perf_regs.h` enum order.
- Integration role: supplies realistic register dumps for unwind validation.
- Risks/study notes: stores 32-bit registers into 64-bit slots with 8-byte stride; saves PC as LR to skip the helper frame intentionally.
