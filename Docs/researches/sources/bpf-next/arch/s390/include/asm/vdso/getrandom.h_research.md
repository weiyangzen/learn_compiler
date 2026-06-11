# Research: sources/bpf-next/arch/s390/include/asm/vdso/getrandom.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/vdso/getrandom.h`
VDSO-side syscall fallback helper for `getrandom()` implemented via `syscall3(__NR_getrandom, ...)`. Dependencies on VDSO/syscall/page headers show this is a thin userspace-facing convenience path, not a true in-VDSO RNG implementation.
