# Research: sources/bpf-next/arch/arm/include/asm/kfence.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/kfence.h`
Purpose: ARM KFENCE pool setup and page protection helpers. Key symbols are `split_pmd_page()`, `arch_kfence_init_pool()`, and `kfence_protect_page()`, which may split PMD mappings into PTEs and toggle page validity. Depends on page-table allocation, `set_memory_valid()`, and init MM globals; this adapts generic KFENCE to ARM section/PMD mappings. Risks/study: pool init can fail on allocation, and correctness depends on breaking large mappings before per-page guarding.
