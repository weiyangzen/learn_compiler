# Research: sources/bpf-next/arch/x86/kernel/rethook.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/rethook.c`
- Purpose: x86 rethook trampoline implementation that hijacks return addresses, synthesizes `pt_regs`, runs generic rethook handlers, and restores the original return target.
- Important symbols/config: assembly symbol `arch_rethook_trampoline`, C helpers `arch_rethook_trampoline_callback()`, `arch_rethook_fixup_return()`, `arch_rethook_prepare()`. `NOKPROBE_SYMBOL` and stack-frame annotations are important to tooling.
- Dependencies/integration: depends on kprobes register-save macros, `rethook_trampoline_handler()`, unwinder expectations, and kernel segment constants.
- Risks: stack layout is part of the ABI between the assembly trampoline and C callback. The code deliberately creates a non-standard frame; unwinder annotations are required for tooling sanity.
- Study notes: the key trick is replacing the live return address with the trampoline, then letting the generic handler rewrite the saved frame back to the real target.
