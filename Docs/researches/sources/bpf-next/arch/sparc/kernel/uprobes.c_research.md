# Research: sources/bpf-next/arch/sparc/kernel/uprobes.c

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/uprobes.c`
- Purpose: SPARC uprobe backend for software breakpoints, XOL single-stepping, and notifier integration.
- Important symbols/config: `arch_uprobe_copy_ixol()`, `arch_uprobe_analyze_insn()`, `arch_uprobe_skip_sstep()`, `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `uprobe_trap()`, `arch_uprobe_exception_notify()`, `arch_uretprobe_hijack_return_addr()`.
- Dependencies/integration: tied to trap numbers `0x173/0x174` exposed in `ttable_64.S`, generic uprobes core callbacks, and SPARC branch/delay-slot semantics.
- Risks/study notes: `arch_uprobe_analyze_insn()` currently accepts everything visible here, so the backend leans on runtime fixups rather than front-loaded rejection. The delay-slot annul-bit rewrite in `arch_uprobe_copy_ixol()` is the main SPARC-specific correctness detail.
