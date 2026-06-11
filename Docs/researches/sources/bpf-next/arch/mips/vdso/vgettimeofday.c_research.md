# Research: sources/bpf-next/arch/mips/vdso/vgettimeofday.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/vdso/vgettimeofday.c`
- Purpose/integration: C wrappers exposing VDSO time APIs for MIPS64 and compat userspace.
- Key symbols/deps: ABI-specific definitions of `__vdso_clock_gettime`, `__vdso_gettimeofday`, `__vdso_clock_getres`, and for non-ABI64 also `__vdso_clock_gettime64` / `__vdso_clock_getres_time64`, all delegating to generic `__cvdso_*` helpers from `vdso/gettime.h`.
- Study notes: `__vdso_gettimeofday` exists only when `CONFIG_MIPS_CLOCK_VSYSCALL` is enabled, explicitly letting libc fall back to syscalls otherwise.
