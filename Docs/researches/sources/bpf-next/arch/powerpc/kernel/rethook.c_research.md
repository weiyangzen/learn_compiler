# Research: sources/bpf-next/arch/powerpc/kernel/rethook.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rethook.c`
Purpose: PowerPC return-hook trampoline used by rethook/kprobes to intercept function returns.

Important symbols/configuration: inline assembly defines `arch_rethook_trampoline` as `nop; blr`; `trampoline_rethook_handler()` invokes `rethook_trampoline_handler()` from a kprobe pre-handler; `arch_rethook_prepare()` saves the original link register and stack frame, then rewrites `regs->link` to the trampoline; `arch_rethook_fixup_return()` repairs `nip` and `link` differently for trap-based vs optprobe-based return paths; `arch_init_kprobes()` registers the trampoline kprobe.

Dependencies/integration: depends on kprobes infrastructure and generic rethook core; uses PowerPC calling convention (`link`, `gpr[1]`, `nip`) directly.

Risks: return-address repair is architecture- and probe-path-specific; the `orig_ret_address - 4` adjustment is subtle and tied to kprobe instruction emulation semantics.

Study notes: the core idea is LR rewriting rather than stack patching alone; the comments around the two return paths are the most important part.
