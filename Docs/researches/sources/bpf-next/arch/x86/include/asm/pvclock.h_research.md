# Research: sources/bpf-next/arch/x86/include/asm/pvclock.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/pvclock.h`
- Higher-level pvclock helpers: read/version helpers, delta scaling, wallclock conversion, watchdog touch, and CPU0 vsyscall-time mapping access.
- Depends on `pvclock-abi.h` and clocksource infrastructure; used by Xen/KVM timekeeping fast paths. Risk is concurrency/order correctness: `pvclock_read_begin()`/`pvclock_read_retry()` rely on `virt_rmb()`, and `pvclock_scale_delta()` uses arch-specific inline asm that is performance- and correctness-critical.
