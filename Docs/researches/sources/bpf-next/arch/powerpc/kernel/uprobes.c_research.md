# Research: sources/bpf-next/arch/powerpc/kernel/uprobes.c

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/uprobes.c`
- Purpose: PowerPC architecture support for uprobes, out-of-line execution, and uretprobe return-address hijacking.
- Important symbols/config: `arch_uprobe_analyze_insn()`, `arch_uprobe_pre_xol()/post_xol()/abort_xol()`, `arch_uprobe_skip_sstep()`, notifier `arch_uprobe_exception_notify()`, and `arch_uretprobe_hijack_return_addr()`. It rejects unaligned or un-single-step-able instructions and special-cases prefixed instructions near 64-byte boundaries.
- Integration/risk/study notes: depends on `asm/sstep.h`, PowerPC instruction helpers, and die notifiers from trap handling. Correctness hinges on preserving `thread.trap_nr` across XOL and on branch-emulation behavior noted in the post-XOL comment.
