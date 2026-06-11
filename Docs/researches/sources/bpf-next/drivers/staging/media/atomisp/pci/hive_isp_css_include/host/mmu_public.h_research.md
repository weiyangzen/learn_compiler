# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/mmu_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/mmu_public.h`
MMU control API plus inline MMIO helpers. Important functions are page-table base index set/get, cache invalidation, and inline `mmu_reg_store/load`, which assert `ID < N_MMU_ID` and valid `MMU_BASE[ID]`, then call `ia_css_device_store/load_uint32`. Integration-wise this is one of the few files with concrete implementation logic; risk is tight coupling to initialized device-access callbacks and 32-bit MMU register width assumptions.
