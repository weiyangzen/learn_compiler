# Research: sources/bpf-next/include/drm/drm_mipi_dsi.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_mipi_dsi.h`
- Purpose: core MIPI DSI bus/peripheral API. It defines DSI messages/packets, host and device abstractions, DCS/generic transfer helpers, and convenience macros for repeated panel command sequences.
- Important symbols: `struct mipi_dsi_msg`, `struct mipi_dsi_packet`, `struct mipi_dsi_host_ops`, `struct mipi_dsi_host`, `struct mipi_dsi_device`, `struct mipi_dsi_multi_context`, and `struct mipi_dsi_driver`. Large helper surface covers host/device registration, attach/detach, compression, generic read/write, and DCS command families.
- Dependencies/configuration: depends on Linux device model, delays, OF lookup helpers, and DRM DSC types. Mode flags and pixel formats encode core DSI link configuration. `mipi_dsi_pixel_format_to_bpp()` is an inline format translator.
- Integration role: common transport/control API used by panel and bridge drivers; the `*_multi` and `mipi_dsi_dual*` helpers are specifically aimed at batching error handling or mirroring commands across dual-DSI links.
- Risks/study notes: the header itself warns that `mipi_dsi_dual()` re-evaluates arguments twice, so callers must avoid side-effecting expressions. `mipi_dsi_multi_context.accum_err` intentionally turns later operations into no-ops after first failure, which is convenient but can hide partial-sequence state unless callers inspect the final error.
