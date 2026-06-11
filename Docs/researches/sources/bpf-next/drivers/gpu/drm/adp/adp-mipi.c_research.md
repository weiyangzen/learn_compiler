# Research: sources/bpf-next/drivers/gpu/drm/adp/adp-mipi.c

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/adp/adp-mipi.c`
Apple Display Pipe MIPI DSI host/bridge driver: it defines MMIO register offsets/status bits, `struct adp_mipi_drv_private`, FIFO-polled packet write/read helpers, `mipi_dsi_host_ops`, a minimal component endpoint, bridge attach logic, and platform probe/remove. Dependencies are component framework, OF graph bridge lookup, `readl_poll_timeout`, platform MMIO mapping, DRM bridge APIs, and MIPI DSI packet helpers; integration role is to expose a DSI host and insert a DRM bridge that chains to the next OF bridge on port 1. Risks are polling-only command/data FIFO handling with fixed timeout, minimal synchronization/state management, and sparse component bind/unbind logic. Study notes: `adp_dsi_host_transfer()` and `adp_dsi_host_attach()` are the main execution points.
