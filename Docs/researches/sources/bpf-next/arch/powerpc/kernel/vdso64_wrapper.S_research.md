# Research: sources/bpf-next/arch/powerpc/kernel/vdso64_wrapper.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso64_wrapper.S`
- Purpose: embeds the built 64-bit vDSO blob.
- Important symbols/config: same pattern as the 32-bit wrapper with `vdso64_start`/`vdso64_end`.
- Integration/risk/study notes: this file is part of the kernel/vDSO ABI pipeline rather than logic, but without it `vdso.c` has nothing to map.
