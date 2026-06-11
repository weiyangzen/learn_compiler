# Research: sources/bpf-next/drivers/media/platform/mediatek/vpu/mtk_vpu.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vpu/mtk_vpu.c`
- Purpose: low-level MT8173-era VPU driver handling firmware load/boot, shared-memory IPI messaging, watchdog reset, extended memory allocation, IRQ processing, suspend/resume, and debugfs status.
- Important symbols/configuration: `struct mtk_vpu` owns TCM/config regs, extended DMA memory, IPI descriptors, shared send/recv buffers, clock/watchdog state, and ACK bookkeeping. Firmware names are `vpu_p.bin`/`vpu_d.bin` with newer `mediatek/mt8173/...` fallbacks. IPI transport uses `struct share_obj` in DTCM. `vpu_load_firmware()` downloads P/D images, boots the VPU, and waits for `IPI_VPU_INIT`.
- Dependencies: clock API, DMA-coherent allocation, firmware loader, DT resources, reserved memory, IRQs, and the VPU header API used by codec drivers (`vpu_ipi_register`, `vpu_ipi_send`, `vpu_mapping_dm_addr`, capability getters, watchdog registration).
- Integration role: foundational firmware transport for codec stacks using the legacy VPU rather than SCP abstraction. Decoder/encoder VPU wrappers above ultimately depend on these exported symbols on supported SoCs.
- Risks: highly hardware/ABI-sensitive. Shared-buffer size is fixed at 48 bytes, so larger messages must use alternate transports or extended protocols elsewhere. Clocking and watchdog refcounting are manual. `vpu_ipi_send()` serializes all clients via `vpu_mutex`, so long/failed transactions can block unrelated codec work. Suspend requires the VPU to reach idle within timeout.
- Study notes: DTCM vs extended memory split is important: small DM addresses map into TCM plus `VPU_DTCM_OFFSET`, larger ones into coherent extended memory. Probe decides 4GB mode based on total RAM and adjusts extended-memory programming accordingly.
