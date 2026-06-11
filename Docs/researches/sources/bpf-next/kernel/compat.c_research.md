# Research: sources/bpf-next/kernel/compat.c

Source group: `group-003909-a617b8f7e85b`
Grouped report: `Docs/researches/groups/group-003909-a617b8f7e85b_research.md`

## `sources/bpf-next/kernel/compat.c`
- Purpose: 32-bit compatibility helpers on 64-bit kernels for selected syscalls and structure/bitmap translations.
- Important symbols/configuration: compat syscall implementations `sigprocmask`, `sched_setaffinity`, `sched_getaffinity`; helpers `put_compat_rusage()`, `compat_get_user_cpu_mask()`, `get_compat_sigevent()`, `compat_get_bitmap()`, `compat_put_bitmap()`, `get_compat_sigset()`.
- Dependencies: signal-set manipulation, scheduler affinity APIs, usercopy/access helpers, compat ABI types, endianness handling for `compat_sigset_t`.
- Integration role: bridges user ABI differences for compat tasks, especially CPU affinity bitmaps and signal/time/resource structures.
- Risks: bitmap translation is width- and alignment-sensitive; affinity getters reject undersized or misaligned buffers; endian-specific signal-set conversion has architecture-dependent layout assumptions.
- Study notes: `compat_get_bitmap()` / `compat_put_bitmap()` are low-level ABI building blocks reused by affinity handling; `sched_setaffinity` allocates a kernel cpumask and normalizes shorter user masks.
