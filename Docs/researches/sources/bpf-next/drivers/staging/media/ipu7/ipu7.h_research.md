# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7.h`
- Purpose: shared IPU7 core header defining firmware names, PCI IDs, hardware-version helpers, MMU/ZLX/UAO capacity limits, firmware code address window, and the main `ipu7_device`/platform-data structs consumed by `ipu7.c` and related subsystems.
- Important symbols/config: `enum ipu_version`, `IPU7/7P5/8_FIRMWARE_NAME`, `IPU_FW_CODE_REGION_*`, `IPU_DMA_MASK`, `IPU_MMU_ADDR_BITS[_NON_SECURE]`, and the layout structs `ipu7_mmu_hw`, `ipu7_hw_variants`, `ipu_isys_internal_pdata`, `ipu_psys_internal_pdata`.
- Dependencies/integration: includes PCI/types/list and `ipu7-buttress.h`; exposes init/logging APIs `ipu_internal_pdata_init()` and `ipu7_dump_fw_error_log()`. The MMU config array sizes here constrain all static tables in `ipu7.c`.
- Risks/study notes: this header mixes generic core state with very hardware-specific table shapes, so any MMU stream-count change must stay within the fixed maxima (`IPU_MMU_MAX_*`, `IPU_UAO_PLANE_MAX_NUM`). `request_cpd_fw()` is declared but not implemented in the visible subset.
