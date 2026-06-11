# Research: sources/bpf-next/kernel/rseq.c

Source group: `group-003931-4d93e9280370`
Grouped report: `Docs/researches/groups/group-003931-4d93e9280370_research.md`

## `sources/bpf-next/kernel/rseq.c`
- Purpose: kernel implementation of restartable sequences, including registration syscall handling, exit-to-user slowpath updates, signal/syscall abort handling, debug/trace hooks, and optional slice-extension support.
- Important symbols: `SYSCALL_DEFINE4(rseq)` dispatches register/unregister/reregister; `rseq_register()` initializes the user TLS area and task-local kernel state; `__rseq_handle_slowpath()`, `__rseq_signal_deliver()`, and `__rseq_debug_syscall_return()` are the main runtime fixup points.
- Configuration and dependencies: `CONFIG_TRACEPOINTS` adds trace helpers, `CONFIG_RSEQ_STATS` adds debugfs stats, `CONFIG_RSEQ_SLICE_EXTENSION` adds hrtimer-based slice grants plus `rseq_slice_extension_prctl()` and `rseq_slice_yield`. The file depends on task `rseq` state, arch regs, user-access helpers, and debugfs.
- Integration role: bridges the userspace ABI (`struct rseq`, flags, alignment/length rules, signal signature) with scheduler and return-to-userspace hooks. Version handling is visible: legacy v1 accepts the original 32-byte area, while larger aligned areas can enable v2 behavior on generic IRQ-entry architectures.
- Risks and study notes: many failure paths deliberately `force_sig(SIGSEGV)` on user-memory corruption or ABI inconsistency; behavior is highly config-dependent; the slice-extension path mixes syscall work, preemption state, per-CPU timers, and userspace-visible control words, so ordering and revocation logic are the key areas to study.
