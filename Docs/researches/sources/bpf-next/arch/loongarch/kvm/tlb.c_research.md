# Research: sources/bpf-next/arch/loongarch/kvm/tlb.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/tlb.c`
- Very small TLB maintenance helper file for KVM root-mode guest mappings.
- `kvm_flush_tlb_all()` invalidates all guest-tagged TLB entries with interrupts disabled using `invtlb_all(INVTLB_ALLGID, ...)`.
- `kvm_flush_tlb_gpa()` invalidates the TLB entry for a GPA using current guest ID from `GSTAT`; it asserts IRQs are disabled and masks the GPA to page-pair granularity.
- Integration role is low-level support for MMU fault handling, VPID recycling, and request-driven flushes from other KVM code.
- Study note: `gpa &= (PAGE_MASK << 1)` shows the hardware invalidation granularity is larger than a single page.
