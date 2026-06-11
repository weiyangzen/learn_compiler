# Research: sources/bpf-next/drivers/soc/mediatek/mtk-mmsys.c

Source group: `group-003289-147066e38e74`
Grouped report: `Docs/researches/groups/group-003289-147066e38e74_research.md`

## `sources/bpf-next/drivers/soc/mediatek/mtk-mmsys.c`
Purpose: shared MediaTek multimedia system driver handling display path routing, reset control, VDO/VPP helper programming, and child device registration.

Important symbols/config:
- `struct mtk_mmsys_driver_data` instances bind compat strings to clock-driver name, route table, reset info, VPP/VDO role, and optional `vsync_len`.
- `mtk_mmsys_update_bits()` prefers CMDQ packet writes when `mediatek,gce-client-reg` is available, otherwise falls back to CPU MMIO RMW.
- Exported helpers include `mtk_mmsys_ddp_connect/disconnect()`, mixer/HDR configuration, DPI format selection, and VPP resize/DCM control.
- Implements a reset controller using `sw0_rst_offset`, optional reset-ID translation table, and spinlock-protected bit updates.

Dependencies/integration:
- Central consumer of all SoC-specific `*-mmsys.h` route tables.
- Registers a clock pseudo-device and, unless `is_vppsys`, a `"mediatek-drm"` child platform device.
- Optional CMDQ integration ties it to the CMDQ helper without hard runtime dependence.

Risks/study notes:
- `mtk_mmsys_remove()` always unregisters `drm_pdev`, but VPP-only probes skip creating it; correctness depends on `platform_device_unregister(NULL)` being tolerated.
- `mtk_mmsys_ddp_connect()` iterates all routes and does not `break`, so duplicate edges program every matching register by design.
- MT8188 `vsync_len` handling is a hidden side effect of any connect call.
