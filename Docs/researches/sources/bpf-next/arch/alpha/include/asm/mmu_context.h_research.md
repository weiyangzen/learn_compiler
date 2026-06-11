# Research: sources/bpf-next/arch/alpha/include/asm/mmu_context.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/mmu_context.h`
Purpose: Alpha ASN-based MM context allocation, switch, activation, and lazy-TLB hooks. Key symbols: `MAX_ASN`, `cpu_last_asn`, `__get_new_mm_context()`, `ev5_switch_mm()`, `check_mmu_context()`, `init_new_context()`, `enter_lazy_tlb()`. Depends on `asm/pal.h`, `asm/smp.h`, `asm/io.h` for `virt_to_phys`, and thread PCB layout. Risks/study: correctness depends on ASN versioning and SMP `need_new_asn/asn_lock` handshakes; stale contexts are invalidated by zeroing `mm->context[cpu]`.
