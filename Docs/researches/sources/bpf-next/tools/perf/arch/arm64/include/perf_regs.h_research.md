# Research: sources/bpf-next/tools/perf/arch/arm64/include/perf_regs.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/perf/arch/arm64/include/perf_regs.h`
- Purpose: arm64 perf-register ABI bridge.
- Important symbols/config: temporary macro alias `perf_event_arm_regs` for UAPI include compatibility, `perf_regs_load()`, `PERF_REGS_MASK/MAX`, 64-bit regs ABI constant.
- Dependencies: arm64 UAPI perf-regs header.
- Integration role: shared by unwind tests, libunwind adapter, and record options helpers.
- Risks/study notes: macro aliasing around the include is a compatibility shim worth remembering when tracing build issues.
