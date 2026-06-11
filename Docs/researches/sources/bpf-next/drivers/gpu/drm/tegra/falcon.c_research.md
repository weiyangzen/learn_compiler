# Research: sources/bpf-next/drivers/gpu/drm/tegra/falcon.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/falcon.c`
- Purpose: generic Falcon microcontroller loader/boot helper for Tegra DRM engines. It reads firmware via Linux firmware API, endian-fixes it into a DMA-visible buffer, parses a simple NVIDIA firmware container, DMA-copies code/data into Falcon IMEM/DMEM, then starts the Falcon CPU.
- Important symbols: `falcon_wait_idle()`, `falcon_copy_chunk()`, `falcon_parse_firmware_image()`, `falcon_boot()`, `falcon_execute_method()`. Firmware parsing expects `struct falcon_fw_bin_header_v1` magic `0x10de` or `0x10fe`, `version == 1`, and fills `firmware.bin_data/code/data`.
- Dependencies/integration: uses MMIO offsets/macros from `falcon.h`, Linux `request_firmware()`, `release_firmware()`, DMA-facing `firmware.iova/virt`, and `readl_poll_timeout()` for scrub/DMA/idle waits. Callers must allocate/populate `falcon->firmware.virt` and `iova` before `falcon_load_firmware()`/`falcon_boot()`.
- Risks/study notes: `falcon_boot()` ignores return values from `falcon_copy_chunk()` inside the loops, so DMA queue-full failures would be dropped until final idle wait. Segment copies advance in fixed 256-byte steps with no visible remainder handling, implying firmware section sizing must match Falcon DMA granularity.
