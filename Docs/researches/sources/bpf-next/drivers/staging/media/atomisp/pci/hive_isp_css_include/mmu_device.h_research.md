# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/mmu_device.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/mmu_device.h`
MMU-device wrapper that includes `system_local.h`, `mmu_local.h`, and `mmu_public.h` directly because `mmu.h` already exists. Unlike most peers, it does not offer a public/private inline split. Integration note: `mmu_public.h` already contains inline register access, so this file is just a naming bridge.
