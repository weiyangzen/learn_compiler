# Research: sources/bpf-next/arch/arm/include/asm/page.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/page.h`
Purpose: top-level ARM page abstraction choosing MMU vs nommu paths and CPU-specific user page copy/clear routines. Key symbols/config: selection logic for `_USER`/`MULTI_USER`, `struct cpu_user_fns`, declarations for per-CPU copy/clear implementations, `copy_user_highpage`, `clear_user_highpage`, `copy_page`, page-table type includes, and `VMA_DATA_DEFAULT_FLAGS`. Dependencies/integration: central include point before `memory.h`; ties together CPU cache models, LPAE/non-LPAE pgtable types, and kuser helper presence. Risks/study notes: CPU model selection via config is brittle and compile-time checked; on MMU builds, user highpage operations are architecture-tuned and not interchangeable.
