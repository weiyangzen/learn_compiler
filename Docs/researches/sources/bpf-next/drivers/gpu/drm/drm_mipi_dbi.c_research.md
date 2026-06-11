# Research: sources/bpf-next/drivers/gpu/drm/drm_mipi_dbi.c

Source group: `group-001633-68509cc446c3`
Grouped report: `Docs/researches/groups/group-001633-68509cc446c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_mipi_dbi.c`
- **Purpose:** Helper library for tiny DRM drivers targeting MIPI DBI display controllers, especially SPI-backed Type C option 1 and 3 devices.
- **Important symbols:** Command path `mipi_dbi_command_read()/command_buf()/command_stackbuf()`, framebuffer conversion `mipi_dbi_buf_copy()`, flush path `mipi_dbi_fb_dirty()`, helpers for mode/plane/crtc/connector validation and update, power/reset helpers `mipi_dbi_poweron_*()` and `mipi_dbi_hw_reset()`, SPI backends `mipi_dbi_typec1_command`, `mipi_dbi_typec3_command`, `mipi_dbi_spi_transfer()`, and `mipi_dbi_spi_init()`. Debugfs support lives behind `CONFIG_DEBUG_FS`.
- **Dependencies/configuration:** Pulls in SPI, GPIO, regulator, backlight, DRM atomic/shadow-plane helpers, GEM framebuffer CPU-access helpers, DRM format conversion helpers, and MIPI DCS command definitions. Large SPI support is guarded by `CONFIG_SPI`.
- **Integration role:** Driver authors initialize `struct mipi_dbi`/`mipi_dbi_dev`, wire `command`, allocate TX buffers, then reuse generic atomic-update and mode helpers to drive panel updates with correct pixel conversion and bus formatting.
- **Risks:** The command path requires DMA-safe buffers, so even single-byte commands are duplicated before transfer. Endianness handling is subtle for RGB565: option 3 can use 16 bpw directly, otherwise the library or caller must byte-swap appropriately. Read support is restricted to whitelisted commands; option 1 reads are unsupported when the SPI host cannot do 9 bpw.
- **Study notes:** `drm_mipi_dbi_dev_init()` rotates the fixed mode in-place for 90/270 degree setups and sizes `tx_buf` either to caller request or a full frame. The flush fast path only skips copying when the update is full-screen, no byte swap is needed, the framebuffer format is already suitable, and a D/C GPIO path is available; otherwise it converts into `tx_buf`. Debugfs `"command"` allows manual hex command writes and readable-command dumps, limited to 64 parameters.
