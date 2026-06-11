# Research: sources/bpf-next/arch/alpha/include/asm/percpu.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/percpu.h`
Purpose: documents Alpha module/per-cpu GP displacement issue and defers to generic percpu support. Key symbols: none beyond comment. Role: marks why `CONFIG_ARCH_MODULE_NEEDS_WEAK_PER_CPU` matters on Alpha. Risks/study: the note is important for module ABI/codegen, even though code is generic.
