# Research: sources/bpf-next/arch/loongarch/include/asm/kfence.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kfence.h`
LoongArch-specific KFENCE pool remap and guard-page toggling. `arch_kfence_init_pool()` remaps the pool into a VM area and rewrites `page_address()` aliases, while `kfence_protect_page()` flips `_PAGE_VALID|_PAGE_PRESENT` and flushes a local TLB entry. Integration is memory debugging; the risky part is direct PTE surgery plus TLB maintenance.
