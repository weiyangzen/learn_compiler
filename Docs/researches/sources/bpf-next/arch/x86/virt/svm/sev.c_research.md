# Research: sources/bpf-next/arch/x86/virt/svm/sev.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/virt/svm/sev.c`
Purpose: host-side AMD SEV-SNP infrastructure: RMP table discovery/mapping, E820 fixups, SNP enable/prepare/shutdown, RMP entry lookup/update, direct-map adjustment, and leaked-page tracking. Important symbols: `struct rmpentry`, `struct rmpentry_raw`, segmented/non-segmented RMP helpers, `snp_fixup_e820_tables()`, `snp_prepare()`, `snp_shutdown()`, `snp_rmptable_init()`, `snp_probe_rmptable_info()`, `snp_lookup_rmpentry()`, `psmash()`, `rmp_make_private/shared()`, `__snp_leak_pages()`, `kdump_sev_callback()`. Dependencies: MSRs, CPUID leaves, memblock/e820, memremap, IOMMU SNP enable, page-table lookup helpers, `cc_platform` state, firmware ABI return codes. Integration role: foundational host memory-ownership machinery for SNP/KVM. Risks/study notes: this is one of the most failure-sensitive files here; RMP sizing and segmentation math must exactly match firmware/CPU behavior, direct-map splitting avoids host crashes on mixed shared/private PFNs, and many paths assume early-boot or crash-context constraints.
