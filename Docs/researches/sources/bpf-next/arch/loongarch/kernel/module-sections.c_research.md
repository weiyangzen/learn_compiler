# Research: sources/bpf-next/arch/loongarch/kernel/module-sections.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/module-sections.c`
Purpose: pre-sizing and emission support for module GOT/PLT/ftrace trampoline sections. Important symbols are `module_emit_got_entry`, `module_emit_plt_entry`, `count_max_entries`, and `module_frob_arch_sections`; relocations are sorted and deduplicated to compute maximum entry counts for `.got`, `.plt`, `.plt.idx`, and optional `.ftrace_trampoline`. Dependencies include ELF section headers, relocation types like `R_LARCH_B26` / `R_LARCH_GOT_PC_HI20`, module arch-private section metadata, and ftrace PLT constants. Integration role: architecture-specific module loader preparation before relocations are applied. Risks/study notes: malformed modules with unmatched GOT relocations are rejected late via max-entry overflow; only relocations against executable sections contribute to PLT/GOT sizing.
