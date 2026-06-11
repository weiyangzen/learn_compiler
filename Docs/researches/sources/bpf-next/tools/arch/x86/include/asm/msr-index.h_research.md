# Research: sources/bpf-next/tools/arch/x86/include/asm/msr-index.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/msr-index.h`
- Large constant catalog of MSR indices and bit definitions for x86 architectural, Intel-, and AMD-specific registers. Key clusters include EFER, speculation-control MSRs, PEBS/PT/LBR/perf counters, PAT/MTRR, CET, VMX/SVM/SEV/TDX, thermal/power, and many family-specific AMD registers.
- Depends on `linux/bits.h`; this is tooling-facing hardware ABI data used by perf/virtualization/inspection code. Risk is semantic drift: many bits are architecture contracts, some are synthesized-for-guests or policy masks, and names/comments are often the only documentation visible in code. Best studied by subsystem group rather than linearly.
