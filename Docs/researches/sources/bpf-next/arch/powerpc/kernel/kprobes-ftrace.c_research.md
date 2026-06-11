# Research: sources/bpf-next/arch/powerpc/kernel/kprobes-ftrace.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/kprobes-ftrace.c`
Purpose: optimized kprobe hit handling when a probe can ride on ftrace instead of a trap breakpoint.

Important symbols/configuration: `kprobe_ftrace_handler()` acquires ftrace recursion protection, resolves the probe at `nip`, adjusts PowerPC `NIP` backward by `MCOUNT_INSN_SIZE` for pre-handler semantics, then emulates completion and optional post-handler invocation; `arch_prepare_kprobe_ftrace()` marks the probe as having no copied instruction slot.

Dependencies/integration: depends on ftrace callbacks/regs, generic kprobe state (`current_kprobe`, `kprobe_ctlblk`), and PowerPC calling convention for ftrace sites.

Risks: recursion handling and `NIP` adjustment are architecture-specific; unlike trap-based probes there is no instruction copy, so semantics rely on the ftrace interception point matching the expected function entry location.

Study notes: compare with `kprobes.c` to see the optimized path avoiding breakpoint/single-step machinery.
