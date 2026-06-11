# Research: sources/bpf-next/arch/powerpc/platforms/powernv/pci-sriov.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/pci-sriov.c`
- Purpose: PowerNV-specific SR-IOV support that maps each VF into its own PE by reshaping IOV BAR allocation and programming M64 window mappings.
- Important symbols/config: `pnv_pci_ioda_fixup_iov_resources()`, `pnv_pci_iov_resource_alignment()`, `pnv_pci_vf_assign_m64()/release_m64()`, `pnv_pci_vf_resource_shift()`, `pnv_ioda_setup_vf_PE()`, `pnv_pci_sriov_enable()/disable()`, `struct pnv_iov_data`.
- Dependencies: IODA PE allocator, OPAL M64 window APIs, PCI SR-IOV resource helpers, per-device `archdata.iov_data`, VF PDN creation/removal helpers.
- Integration role: hooks into PCI core fixup/alignment/enable/disable phases to coerce PF IOV BARs into a layout compatible with firmware MMIO-to-PE mapping rules.
- Risks: behavior depends on M64 window availability and PHB type; segmented-window shifting creates reserved “holes” in the parent resource tree; single-mode mapping consumes many M64 BARs and can fail under resource pressure.
- Study notes: the file’s long comment is essential context: most of the complexity exists because SR-IOV BAR size/alignment rules do not naturally match the IODA MBT hardware model.
