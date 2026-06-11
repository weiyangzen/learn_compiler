# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.c

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.c`
- Purpose: implements the full GuC/HuC/GSC firmware lifecycle for i915 GT uC support: platform-based blob selection, user override handling, firmware fetch/validation, GEM object creation, GGTT binding, DMA upload, RSA extraction, cleanup, and debug dumping.
- Important symbols/config: firmware selection tables built from `INTEL_GUC_FIRMWARE_DEFS`, `INTEL_HUC_FIRMWARE_DEFS`, `INTEL_GSC_FIRMWARE_DEFS`; `uc_fw_blob`/`uc_fw_platform_requirement`; lifecycle entrypoints `intel_uc_fw_init_early`, `intel_uc_fw_fetch`, `intel_uc_fw_init`, `intel_uc_fw_upload`, `intel_uc_fw_fini`; special cases include ADL-N remap to ADL-S and MTL HuC/GuC compatibility checks.
- Dependencies/integration: consumes `struct intel_uc_fw` from `intel_uc_fw.h`, CSS layout from `intel_uc_fw_abi.h`, GSC/HuC manifest parsers, Linux firmware loader, GEM shmem/LMEM allocators, GGTT VM insertion, forcewake/MMIO DMA registers, and GT logging/helpers. It is the bridge between firmware files on disk and executable uC images in WOPCM/GGTT.
- Risks/study notes: ordering of blob tables is critical and runtime-validated; fallback search mutates `file_selected.path` state across retries; GSC-managed binaries may still carry embedded CSS headers at `dma_start_offset`; GGTT placement assumes fixed reserved slices per FW type and per media GT; RSA handling has a split path when hardware cannot read the signature from the main firmware placement.
