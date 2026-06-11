# Research: sources/bpf-next/drivers/scsi/ips.h

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/ips.h`
- Purpose: legacy ServeRAID/Adaptec IPS driver master header. It defines the controller register map, opcodes, device IDs, firmware/version constants, wire-format command/status structs, DMA-facing S/G layouts, host/SCB runtime structs, and passthrough ABI.
- Important symbols/configuration: `IPS_IS_*`/`IPS_USE_*` macros select hardware behavior by PCI device/revision; register offsets like `IPS_REG_*` and bits like `IPS_BIT_*` drive MMIO/PIO programming; command opcodes `IPS_CMD_*` encode firmware requests; `IPS_MAX_*` constants size queues, commands, drives, targets, and buffers; `IPS_VER_*` and `IPS_DEFINE_COMPAT_TABLE()` embed build/version compatibility metadata.
- Data/ABI surface: `IPS_HOST_COMMAND` unions multiple firmware command layouts; `IPS_STATUS`, `IPS_ADAPTER`, `IPS_ENQ`, `IPS_CONF`, `IPS_NVRAM_P5`, `IPS_VERSION_DATA` model controller-owned/shared memory; `ips_passthru_t` and ioctl constants expose user/kernel passthrough format; `ips_ha_t` and `ips_scb_t` are the core in-kernel host/request objects.
- Dependencies/integration: depends on Linux SCSI, PCI, DMA, and MMIO types (`struct scsi_cmnd`, `struct pci_dev`, `dma_addr_t`, `__iomem`). Function pointers in `ips_hw_func_t` abstract per-adapter backends, while `ips_ha_t` aggregates buffers and state for the rest of the driver.
- Risks: many structs appear firmware-packed but are not marked `__packed`, so layout assumptions are architecture/compiler sensitive; several 32-bit DMA/address fields (`uint32_t sg_addr`, `buffer_addr`, `scb_busaddr`) coexist with newer 64-bit DMA usage and compatibility comments; heavy macro logic and old compatibility shims (`min`, `__iomem`) suggest long-lived portability baggage.
- Study notes: treat this file as the IPS hardware/firmware contract. When tracing behavior, start from `ips_ha_t`, `ips_scb_t`, `IPS_HOST_COMMAND`, and the `IPS_CMD_*`/`IPS_REG_*` definitions.
