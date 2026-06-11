# Research: sources/bpf-next/arch/arm64/include/asm/kvm_pkvm.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_pkvm.h`
- Purpose: pKVM-specific host-side interfaces and sizing helpers for protected hypervisor memory, VM creation, and stage-2 page-table operations.
- Key symbols/config: `KVM_MAX_PVMS`, `HYP_MEMBLOCK_REGIONS`, capability/ioctl filters `kvm_pkvm_{ext,ioctl}_allowed()`, memory sizing helpers like `hyp_vmemmap_pages()`, `hyp_s1_pgtable_pages()`, `host_s2_pgtable_pages()`, `hyp_ffa_proxy_pages()`, and pKVM-specific page-table entry points.
- Integration/risk/study: depends on FFA, memblock, scatterlist, `kvm_host.h`, `kvm_pgtable.h`; important because it exposes the resource budgeting logic for protected KVM, which is conservative and sensitive to page-table worst-case growth.
