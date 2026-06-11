# Research: sources/bpf-next/include/linux/userfaultfd_k.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/userfaultfd_k.h`
Purpose: internal kernel API for userfaultfd fault handling, range operations, and VMA helpers. Important symbols: `userfaultfd_ctx`, `vm_uffd_ops`, `uffd_flags_t`, atomic fill modes, copy/zeropage/continue/poison/write-protect APIs, many VMA/pte helper inlines, CONFIG_USERFAULTFD stubs. Dependencies: MM, swap, hugetlb, pte marker helpers, UAPI userfaultfd. Integration role: central contract between mm code and userfaultfd implementation for missing/wp/minor fault interception and non-cooperative events. Risks: locking order in `userfaultfd_ctx` is explicitly documented and easy to violate; mode bits and behavior bits share `uffd_flags_t`; many helpers intentionally disable huge-PMD sharing/fault-around for correctness. Study notes: distinguish VMA registration flags from PTE marker usage; file-backed vs anonymous UFFD-WP differs in marker requirements.
