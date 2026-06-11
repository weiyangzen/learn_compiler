# Research: sources/bpf-next/drivers/gpu/drm/tegra/falcon.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/falcon.h`
- Purpose: Falcon register map, firmware container structs, and the public helper API used by Tegra engines with Falcon firmware.
- Important symbols: MMIO offsets like `FALCON_DMACTL`, `FALCON_DMATRFCMD`, `FALCON_CPUCTL`, interrupt masks/destinations, firmware structs `falcon_fw_bin_header_v1`, `falcon_fw_os_header_v1`, and runtime holders `falcon_firmware` / `falcon`.
- Dependencies/integration: depends on kernel `struct firmware`, DMA address types, device/MMIO ownership provided by engine drivers such as NVDEC/NVJPG.
- Risks/study notes: `struct falcon_fw_os_app_v1` exists but is unused here; container layout support is explicitly version-1 only. `falcon_firmware_section.offset` is `unsigned long`, while DMA/I/O fields are `dma_addr_t`, so code reading should keep address-space distinctions straight.
