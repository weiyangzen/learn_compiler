# Research: sources/bpf-next/tools/arch/arm64/include/uapi/asm/perf_regs.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/perf_regs.h`
- Purpose: defines perf register indices for arm64 sampled register capture.
- Important symbols and deps: `enum perf_event_arm_regs`, `PERF_REG_ARM64_MAX`, pseudo-register `PERF_REG_ARM64_VG`, and `PERF_REG_EXTENDED_MASK`.
- Integration/risk/study notes: enum ordering is an ABI contract with perf tooling and unwind/sample consumers. The jump to `VG = 46` leaves a sparse extended namespace that consumers must not assume is contiguous.
