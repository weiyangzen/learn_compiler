# Research: sources/bpf-next/arch/x86/kernel/aperture_64.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/aperture_64.c`
- Purpose: early-boot aperture repair/allocation logic for AMD GART/IOMMU systems when BIOS or AGP bridge programming is missing or inconsistent.
- Important symbols/config: `gart_iommu_hole_init()`, `early_gart_iommu_check()`, `allocate_aperture()`, `search_agp_bridge()`; policy globals like `fallback_aper_order`, `fallback_aper_force`, `fix_aperture`, `gart_fix_e820`.
- Dependencies: raw early PCI config access, memblock allocation, e820 reservation/update, crash dump / vmcore exclusion hooks, AMD northbridge identification.
- Integration role: runs before full PCI init to ensure a valid GART aperture exists and is consistently programmed across nodes, then arranges for later GART IOMMU initialization.
- Risks: can reserve and permanently sacrifice RAM to fabricate an aperture; direct early PCI programming is fragile; kdump/kexec interactions are explicitly handled because stale apertures can overlap RAM and corrupt memory.
- Study notes: there are two separate concerns: sanity-check/reserve preexisting apertures (`early_gart_iommu_check`) and fully allocate/program/fix them (`gart_iommu_hole_init`).
