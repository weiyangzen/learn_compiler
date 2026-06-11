# Research: sources/bpf-next/drivers/media/platform/renesas/rcar-fcp.c

Source group: `group-002202-7d4f2e6b5ce8`
Grouped report: `Docs/researches/groups/group-002202-7d4f2e6b5ce8_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/rcar-fcp.c`
- Purpose: tiny shared driver for the Renesas Frame Compression Processor, mainly exposing a reference-counted helper API for other media drivers.
- Important symbols: exported API is `rcar_fcp_get()`, `rcar_fcp_put()`, `rcar_fcp_enable()`, `rcar_fcp_disable()`, `rcar_fcp_soft_reset()`, and `rcar_fcp_get_device()`. `struct rcar_fcp_device` only stores device/base/list linkage.
- Configuration: only two registers matter here, `RCAR_FCP_REG_RST` and `RCAR_FCP_REG_STA`; soft reset writes `SOFTRST` then polls `STA_ACT` clear.
- Dependencies/integration: integrates through a global device list protected by `fcp_lock`; consumers locate an FCP instance by OF node and then use runtime PM helpers before memory access.
- Integration role: this is an infrastructure service for other Renesas media blocks, not a standalone V4L2 entity.
- Risks: global singleton list means ordering matters; missing FCP yields `-EPROBE_DEFER`. The API treats `NULL` FCP as no-op in enable/disable/reset, which is convenient but can hide missing wiring.
- Study notes: the driver is intentionally minimal; the public API surface is more important than probe/remove internals.
