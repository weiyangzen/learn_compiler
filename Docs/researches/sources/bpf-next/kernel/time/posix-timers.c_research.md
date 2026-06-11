# Research: sources/bpf-next/kernel/time/posix-timers.c

Source group: `group-003939-540ffe92977e`
Grouped report: `Docs/researches/groups/group-003939-540ffe92977e_research.md`

## `sources/bpf-next/kernel/time/posix-timers.c`
- Purpose: core POSIX clocks/timers implementation: timer object lifetime, ID allocation/hash lookup, syscalls, common hrtimer-backed timer behavior, clock dispatch, and clock table registration.
- Important symbols/config: timer hash infrastructure (`timer_hash_bucket`, `posix_timer_add()`, `lock_timer()`), `struct k_clock` backends, syscall bodies (`timer_create`, `timer_settime`, `timer_gettime`, `timer_delete`, `clock_*`), `common_timer_*()` helpers, `clockid_to_kclock()`, `posixtimer_init()`. Compat syscalls gated by `CONFIG_COMPAT` / `CONFIG_COMPAT_32BIT_TIME`; aux clocks by `CONFIG_POSIX_AUX_CLOCKS`.
- Dependencies: relies on `posix-timers.h` interface, hrtimer core, signal queueing/refcount helpers (`posixtimer_send_sigqueue`, `posixtimer_putref`, `posixtimer_valid`), time namespace conversion, alarm/dynamic/CPU clock backends declared externally.
- Integration role: central dispatcher connecting syscall ABI to clock-specific backends. Negative clock IDs route to `clock_posix_cpu` or `clock_posix_dynamic`; normal IDs index `posix_clocks[]`.
- Risks: timer lifetime is subtle. Hash insertion happens before full initialization, with low-bit tagging in `it_signal` to block premature lookup; deletion is multi-phase and must synchronize with queued signals and RCU. `timer_settime` retry loops depend on `timer_wait_running()` correctness to avoid races with in-flight callbacks.
- Study notes: read together with `posix-timers.h` first, then follow `do_timer_create()`, `lock_timer()`, and `posix_timer_delete()`; the `k_clock` vtable is the main abstraction boundary.
