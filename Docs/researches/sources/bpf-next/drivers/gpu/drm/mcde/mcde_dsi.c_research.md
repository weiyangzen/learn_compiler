# Research: sources/bpf-next/drivers/gpu/drm/mcde/mcde_dsi.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_dsi.c`
Implements the MCDE DSI block as both a DRM bridge and a MIPI DSI host, including direct-command transfers, TE request/IRQ handling, video-mode timing programming, PLL/PHY bring-up, and component binding to the parent MCDE device. Important entry points are `mcde_dsi_host_transfer()`, `mcde_dsi_enable()/disable()`, `mcde_dsi_irq()`, and `mcde_dsi_bind()`; the visible limitations are explicit (`<=16` TX bytes, `<=4` RX bytes, only 1-2 lanes, only panel bridges supported, reset hardcoded to DSI0, many FIXME timing assumptions).
