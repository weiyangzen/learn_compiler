# Research: sources/bpf-next/arch/arm64/kernel/vdso32/vgettimeofday.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso32/vgettimeofday.c`
Purpose: compat vDSO time wrappers for both 32-bit and 64-bit time ABIs. It exposes `__vdso_clock_gettime`, `__vdso_clock_gettime64`, `__vdso_gettimeofday`, `__vdso_clock_getres`, and `__vdso_clock_getres_time64` via common `__cvdso_*` helpers, and defines empty `__aeabi_unwind_cpp_pr{0,1,2}` to satisfy GCC-emitted references. Dependencies are `vdso/gettime.h`, compat time types, and the linker-script exports. Risks: ABI mix of old/new time types is easy to break, and the unwind stubs are compatibility shims rather than real unwinding support.
