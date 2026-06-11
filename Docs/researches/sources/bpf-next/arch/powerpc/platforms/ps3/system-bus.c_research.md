# Research: sources/bpf-next/arch/powerpc/platforms/ps3/system-bus.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/ps3/system-bus.c`
- Purpose: implements the PS3 system bus, device/driver registration, hypervisor open/close mediation, MMIO region management, and DMA ops for SB/IOC0 devices.
- Important symbols/config: global fake parent `ps3_system_bus`; `usage_hack` reference-counts special shared HV opens for USB and GPU; `ps3_open_hv_device()`/`ps3_close_hv_device()` dispatch by `match_id`. `ps3_mmio_region_init()` chooses SB vs IOC0 MMIO ops; per-device DMA ops differ between SB and IOC0.
- Dependencies/integration: integrates with Linux driver core via `bus_type`, uevent/modalias, `device_register()`, `driver_register()`. Uses LV1 device/GPU open/close and MMIO mapping calls plus PS3 DMA mapping helpers.
- Risks/study notes: unsupported or unknown `match_id` paths intentionally `BUG()`. Some DMA paths are incomplete or disabled (`CONFIG_PS3_DYNAMIC_DMA`, IOC0 SG mapping). `ps3_alloc_coherent()` sets local `dma_handle = NULL` on failure instead of `*dma_handle = 0`, so callers rely on the returned pointer, not the handle.
