# Research: sources/bpf-next/include/linux/spinlock_types.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/spinlock_types.h`
- Purpose / key symbols / deps: defines `spinlock_t` layout and initializers, with two incompatible representations. Non-RT maps to embedded `raw_spinlock`; RT maps to `struct rt_mutex_base` plus optional `lockdep_map`. Depends on `spinlock_types_raw.h`, `rtmutex.h` on RT, and `rwlock_types.h`.
- Integration / risks / study notes: this header is the type-level switch that underpins RT semantic differences and static initialization macros like `DEFINE_SPINLOCK`. Risk is any code that assumes field layout or binary equivalence between `spinlock_t` and `raw_spinlock_t`; that is false under `CONFIG_PREEMPT_RT`.
