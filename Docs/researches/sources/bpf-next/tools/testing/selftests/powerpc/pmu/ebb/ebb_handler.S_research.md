# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_handler.S

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_handler.S`
Full userspace EBB exception handler in assembly: saves all GPRs, SPR state, and 64 VSRs to a large stack frame, restores TOC, calls `ebb_hook`, then restores everything and returns with raw `RFEBB`. Dependencies are ELFv1/ELFv2 ABI differences, `reg.h`, and exact register-save layout; this is the most ABI-sensitive file in the EBB subset and the best study target for understanding handler correctness.
