# Research: sources/bpf-next/drivers/cpufreq/powernow-k7.h

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernow-k7.h`
- Purpose: hardware layout header for K7 FID/VID control and status MSRs. `union msr_fidvidctl` and `union msr_fidvidstatus` define the bitfields used by `powernow-k7.c`.
- Integration: the source file relies on symbolic access to `FID`, `VID`, `FIDC`, `VIDC`, `SGTC`, `CFID`, `MFID`, `SVID`, etc., instead of ad hoc masks/shifts. This makes the transition code readable and ties register semantics to the AMD-specific ABI.
- Risks/study notes: bitfield layout is compiler/endianness sensitive in principle, but here it is clearly intended for the target architecture and kernel build model. Review together with the MSR read/write paths to confirm which fields are live inputs versus debug/status.
