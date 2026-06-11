# Research: sources/bpf-next/tools/perf/arch/arm/include/perf_regs.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm/include/perf_regs.h`
- Purpose: ARM perf-register ABI bridge.
- Important symbols/config: imports ARM UAPI register enum, declares `perf_regs_load()`, defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, `PERF_SAMPLE_REGS_ABI`.
- Dependencies: `arch/arm/include/uapi/asm/perf_regs.h`.
- Integration role: shared header for unwind tests and libunwind mapping.
- Risks/study notes: mask assumes `PERF_REG_ARM_MAX < 64`.
