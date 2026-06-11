# Research: sources/bpf-next/arch/arm/mm/pv-fixup-asm.S

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/pv-fixup-asm.S`
Purpose: LPAE page-table remap helper used during physical address space relocation (notably Keystone 2). Important symbols: `lpae_pgtables_remap_asm`; it patches L1/L2 table entries, adjusts TTBR0/TTBR1, flushes I-cache/TLB, and restores SCTLR. Dependencies/integration: assumes identity-mapped execution from `.idmap.text`, uses `_end`, `FDT_FIXED_BASE`, `KERNEL_OFFSET`, and cp15 LPAE `mrrc/mcrr` TTBR access. Risks/study notes: this is boot-critical relocation code with hard-coded table layout assumptions (`L1_ORDER`, `L2_ORDER`); any mismatch with page-table layout or section sizing is catastrophic.
