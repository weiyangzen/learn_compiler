# Research: sources/bpf-next/lib/vdso/gettimeofday.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/vdso/gettimeofday.c`
Purpose: generic vDSO implementations for `clock_gettime`, `gettimeofday`, `time`, and `clock_getres`, including coarse, high-resolution, raw, aux-clock, and time-namespace handling. It is the central generic fast-path for userspace time queries.

Important symbols/config: `vdso_calc_ns`, `vdso_delta_ok`, `vdso_set_timespec`, `vdso_get_timestamp`, `do_hres`, `do_coarse`, `do_aux`, `__cvdso_clock_gettime_common`, `__cvdso_gettimeofday_data`, and optional 32-bit compatibility entry points. Behavior is shaped by `CONFIG_GENERIC_VDSO_OVERFLOW_PROTECT`, `BUILD_VDSO32`, `VDSO_HAS_TIME`, `VDSO_HAS_CLOCK_GETRES`, and arch hooks from `<asm/vdso/gettimeofday.h>`.

Dependencies/integration: depends on the shared `vdso_time_data` layout, arch cycle-counter readers, seqlock-style retry helpers, and syscall fallback stubs from `<vdso/vsyscall.h>`. It is tightly coupled to the datastore/vvar mapping code that exposes the time data to userspace.

Risks/study notes: correctness is dominated by sequence/retry rules and namespace redirection via `vdso_read_begin_timens()`. Overflow protection is optional; when enabled it adds a branch to avoid bad multiplication in the hot path, otherwise the fast path assumes sane deltas.
