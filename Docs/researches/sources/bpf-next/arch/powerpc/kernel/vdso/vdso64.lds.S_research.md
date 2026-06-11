# Research: sources/bpf-next/arch/powerpc/kernel/vdso/vdso64.lds.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/vdso64.lds.S`
- Purpose: 64-bit vDSO linker script.
- Important symbols/config: same general structure as the 32-bit script, but includes `.sfpr`, mandatory firmware fixup section, a different exported symbol set, and aliases `VDSO_sigtramp_rt64` to `__kernel_start_sigtramp_rt64`.
- Integration/risk/study notes: also governs final GOT/TOC placement and removal of `.opd`/PLT/glink sections. It is a key binary-tooling file for understanding the embedded 64-bit blob.
