# Research: sources/bpf-next/include/drm/drm_mipi_dbi.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_mipi_dbi.h`
- Purpose: helper layer for small MIPI DBI LCD controllers, especially SPI-backed “Type C” panels, built on top of DRM simple KMS helpers.
- Important symbols: `struct mipi_dbi` encapsulates transport and GPIO state; `struct mipi_dbi_dev` embeds `struct drm_device` with fixed mode, format, offsets, regulators, backlight, and transfer buffers. Transport helpers include `mipi_dbi_spi_init`, `mipi_dbi_command_*`, `mipi_dbi_spi_transfer`, and power/reset helpers.
- Dependencies/integration: depends heavily on atomic/KMS helpers, GEM shadow helpers, framebuffer helpers, SPI/GPIO/regulator/backlight types. Macros like `DRM_MIPI_DBI_PLANE_FUNCS`, `..._HELPER_FUNCS`, `..._CRTC_FUNCS`, and `..._MODE_CONFIG_FUNCS` provide canned vtable fragments for tiny drivers.
- Integration role: reduces boilerplate for DBI panel drivers by pairing a minimal DRM device with bus-specific command transport and shadow-buffer updates.
- Risks/study notes: `mipi_dbi_command()` assumes `dbi->spi` exists for error logging, which fits Type C but is a coupling worth noticing. `swap_bytes`, `write_memory_bpw`, and `tx_buf9` reflect transport quirks that can easily break scanout formatting if configured incorrectly.
