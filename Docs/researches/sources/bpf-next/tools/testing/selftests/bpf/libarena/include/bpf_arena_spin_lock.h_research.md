# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_arena_spin_lock.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/bpf_arena_spin_lock.h`
Implements a BPF-friendly queued spinlock for arena memory, gated behind `ENABLE_ATOMICS_TESTS` and `__BPF_FEATURE_ADDR_SPACE_CAST`. Core symbols are local `struct __qspinlock`, per-CPU/per-nesting `qnodes[_Q_MAX_CPUS][_Q_MAX_NODES]`, tail encode/decode helpers, `arena_spin_lock_slowpath()`, and public `arena_spin_lock()/arena_spin_unlock()` plus IRQ-save wrappers. It depends on `vmlinux.h`, `bpf_helpers.h`, and local atomic/may-goto primitives from `bpf_atomic.h`; integration is via `arena_spinlock_t` embedded in arena allocators such as `struct buddy`. Main risks are verifier-sensitive bounded loops, hard limits (`_Q_MAX_CPUS=1024`, `_Q_MAX_NODES=4`), manual preemption/IRQ discipline, and architecture quirks that forced a local qspinlock definition.
