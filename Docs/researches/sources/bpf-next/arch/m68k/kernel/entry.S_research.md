# Research: sources/bpf-next/arch/m68k/kernel/entry.S

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/kernel/entry.S`
Purpose: low-level exception, syscall, interrupt, signal-return, and context-switch assembly. Key symbols: `system_call`, `buserr`, `trap`, `ret_from_exception`, `resume`, `auto_inthandler`, `user_inthandler`, `sys_{fork,clone,vfork,rt_sigreturn}`, config split for ColdFire/NOMMU vs classic MMU. Integration/risk/study: this is the core control-flow hub tied to `asm-offsets`, `thread_info` flag bits, `sys_call_table`, and `resume`; study syscall exit paths, signal-return stack reshaping, and the precise register-save ABI first.
