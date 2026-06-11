# Research: sources/bpf-next/arch/powerpc/kernel/vdso/gettimeofday.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso/gettimeofday.S`
- Purpose: assembly wrappers exposing `__kernel_gettimeofday`, `clock_gettime`, `clock_getres`, `time`, and 32-bit-only time64 variants from vDSO C helpers.
- Important symbols/config: macro `cvdso_call` saves LR/TOC, fetches the vDSO time datapage, calls `__c_kernel_*`, and normalizes return/error behavior; `call_time=1` adjusts argument placement for `time()`.
- Integration/risk/study notes: these are thin ABI veneers over `vgettimeofday.c` and generic `__cvdso_*` helpers. The dual-frame setup and argument-register differences are the main assembly details to study.
