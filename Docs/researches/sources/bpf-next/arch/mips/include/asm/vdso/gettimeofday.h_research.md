# Research: sources/bpf-next/arch/mips/include/asm/vdso/gettimeofday.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/vdso/gettimeofday.h`
- Userspace/VDSO-side fallback syscall stubs and hardware counter readers for time syscalls.
- Important symbols: `gettimeofday_fallback`, `clock_gettime*_fallback`, `clock_getres*_fallback`, `read_r4k_count`, `read_gic_count`, `__arch_get_hw_counter`, `mips_vdso_hres_capable`, and `__arch_get_vdso_u_time_data`; depends on ABI (`_MIPS_SIM`) and clocksource configs.
- Risks/study notes: register-clobber lists and syscall numbers are ABI-critical; the fastpath must tolerate concurrent VDSO data updates and explicitly falls back on races.
