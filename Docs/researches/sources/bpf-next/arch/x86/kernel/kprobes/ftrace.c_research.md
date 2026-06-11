# Research: sources/bpf-next/arch/x86/kernel/kprobes/ftrace.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/kprobes/ftrace.c`
- Purpose: ftrace-backed fast path for kprobes, bypassing INT3 when probes are attached at ftrace sites.
- Key symbols/config: `kprobe_ftrace_handler()` and `arch_prepare_kprobe_ftrace()`.
- Dependencies/integration: uses ftrace recursion lock helpers, `ftrace_get_regs()`, `get_kprobe()`, and normal kprobe pre/post handlers while emulating the expected INT3-style IP conventions.
- Risks/study notes: only emulates a minimal singlestep/post-handler path and assumes a 5-byte nop/mcount site; if a pre-handler redirects `regs->ip`, post-handler emulation is skipped.
