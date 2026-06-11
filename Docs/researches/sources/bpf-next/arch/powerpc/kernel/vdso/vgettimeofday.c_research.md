# Research: sources/bpf-next/arch/powerpc/kernel/vdso/vgettimeofday.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/vgettimeofday.c`
- Purpose: PowerPC-named C entrypoints that forward to generic `__cvdso_*` time helpers.
- Important symbols/config: 64-bit exports `__c_kernel_clock_gettime`, `__c_kernel_clock_getres`; 32-bit additionally exports time64 variants. `__c_kernel_gettimeofday()` and `__c_kernel_time()` are common.
- Integration/risk/study notes: architecture-specific only in type signatures and naming. The real time logic lives in generic `__cvdso_*` helpers and the vDSO time datapage.
