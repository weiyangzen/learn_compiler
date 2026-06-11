# Research: sources/bpf-next/arch/arm/include/asm/proc-fns.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/proc-fns.h`
Purpose: dispatch table for CPU-specific low-level operations such as abort handling, reset, idle, page-table switching, and PTE writes. Key symbols/config: `struct processor`, single-CPU vs multi-CPU vtable setup, exported macros/functions like `cpu_proc_init`, `cpu_reset`, `cpu_set_pte_ext`, `cpu_switch_mm`, `cpu_get_pgd()`, `cpu_get_ttbcr()`, `cpu_set_ttbcr()`. Dependencies/integration: heavily used across MM, boot, suspend, and trap code; `asm/glue-proc.h` selects implementation families. Risks/study notes: comment explicitly says assembly depends on struct layout; big.LITTLE hardened branch predictor path constrains some function pointers to match across CPUs.
