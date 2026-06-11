# Research: sources/bpf-next/tools/include/linux/refcount.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/refcount.h`
Purpose: userspace `refcount_t` wrapper mirroring kernel saturating refcount semantics on top of `atomic_t`.

Important symbols/configuration: `refcount_t`, `REFCOUNT_INIT`, `refcount_inc_not_zero`, `refcount_inc`, `refcount_sub_and_test`, `refcount_dec_and_test`. `REFCOUNT_WARN` becomes `BUG_ON` unless `NDEBUG` is set; `__refcount_check` maps to `__must_check` only in debug builds.

Dependencies/integration: requires `linux/atomic.h` and `linux/kernel.h`; uses relaxed/release cmpxchg variants to approximate kernel memory-order contracts.

Risks/study notes: saturation to `UINT_MAX` prevents wraparound but can leak objects; under debug, misuse becomes process-fatal via `BUG_ON`. `refcount_set_release()` is just `atomic_set()` here, so the name suggests stronger semantics than this tools copy visibly enforces.
