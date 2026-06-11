# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_mmu.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_mmu.h`
Secondary MMU helper layer for KVM. It defines `kvm_pte_t`, page-table walk context `kvm_ptw_ctx`, writeability/dirty conventions, minimal cache sizing, and a set of inline walkers/editors such as `kvm_pgtable_offset()`, `kvm_pte_present()`, and `kvm_ptw_enter/exit()`. Integration is GPA-to-HPA translation and dirty/access tracking; the main study point is that KVM repurposes some software PTE bits (`_PAGE_MODIFIED`) differently from host MM.
