# Research: sources/bpf-next/arch/x86/include/asm/extable.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/extable.h`
- Purpose: x86 exception-table entry format and fixup handler declarations.
- Important symbols: `struct exception_table_entry { int insn, fixup, data; }`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup()`, `fixup_exception()`, `ex_get_fixup_type()`, `early_fixup_exception()`, `ex_handler_msr_mce()`, optional `ex_handler_bpf()`.
- Dependencies/integration: consumed by fault handling, objtool/emitted extable metadata, machine-check-specific handlers, and x86-64 BPF JIT exception recovery.
- Risks/study notes: relative extable encoding is binary-tooling relevant; handler selection is keyed by the third `data` field type selector, matching emit macros from `asm.h`.
