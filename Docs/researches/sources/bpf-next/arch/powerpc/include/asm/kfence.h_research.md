# Research: sources/bpf-next/arch/powerpc/include/asm/kfence.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kfence.h`
PowerPC KFENCE hooks for pool initialization and guard-page protection. It exposes `kfence_early_init`, `kfence_disabled`, `disable_kfence()`, `arch_kfence_init_pool()`, `kfence_early_init_enabled()`, and per-arch `kfence_protect_page()` implementations: PPC64 uses `virt_to_page()` plus `__kernel_map_pages()`, while 32-bit manipulates kernel PTE presence and flushes TLBs. Dependencies are `linux/mm.h`, `asm/pgtable.h`, and PPC64 ELF ABI v1 function-prefix handling. Risk/study note: the 32-bit path relies on direct PTE twiddling and asymmetric TLB flush behavior; guard-page bugs here would be architecture-specific and hard to detect.
