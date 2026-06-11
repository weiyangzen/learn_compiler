# Research: sources/bpf-next/include/trace/events/xen.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/xen.h`
- Purpose: extensive Xen tracepoint set for multicall batching, MMU operations, TLB flushes, page-table page lifecycle, and CPU descriptor-table updates.
- Important symbols/config: several event classes/macros reduce duplication (`xen_mc__batch`, `xen_mmu__set_pte`, `xen_mmu_ptep_modify_prot`, `xen_mmu_pgd`); `TRACE_DEFINE_SIZEOF` exports architecture-sized types like `ulong`, `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`; `CONFIG_X86_PAE` and `CONFIG_PGTABLE_LEVELS` gate parts of the MMU event set.
- Dependencies/integration: tightly bound to Xen/x86 page-table and hypercall internals via `<asm/xen/...>` headers; provides low-level ABI for Xen debugging tools.
- Risks/study notes: many events print raw hardware/MMU values, sometimes both native-decoded and raw forms; architecture/config variance is significant.
