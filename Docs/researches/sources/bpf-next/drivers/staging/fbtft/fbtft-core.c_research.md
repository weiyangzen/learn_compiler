# Research: sources/bpf-next/drivers/staging/fbtft/fbtft-core.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fbtft-core.c`
- Purpose: core fbdev lifecycle for small TFT panels. It allocates `fb_info`/`fbtft_par`, wires default `fbtft_ops`, parses platform/property data, requests GPIOs, initializes the panel, registers fb/backlight/sysfs, and tears everything down.
- Important symbols: `fbtft_framebuffer_alloc()`, `fbtft_register_framebuffer()`, `fbtft_probe_common()`, `fbtft_init_display()`, `fbtft_init_display_from_property()`, `fbtft_update_display()`, `fbtft_merge_fbtftops()`, module param `debug`.
- Dependencies/integration: sits on fbdev deferred I/O, gpiod, SPI or platform buses, backlight core, device properties/firmware node APIs, and helper implementations from `fbtft-io.c`, `fbtft-bus.c`, and `fbtft-sysfs.c`. Drivers override behavior by filling `struct fbtft_display`/`struct fbtft_ops`.
- Risks: both init-sequence parsers have strict sentinel/encoding requirements and hard 64-value command buffers; malformed property/init data can fail late. `fbtft_init_display_from_property()` increments through `values[]` aggressively and is worth extra scrutiny for end-of-array handling. The `txbuflen == -1` sentinel intentionally collapses to `0` unless byteswapping/emulation needs a temp buffer, which is non-obvious on first read.
- Study notes: `probe_common()` chooses transport-specific `write_register`, `write_vmem`, and GPIO write functions from `regwidth`/`buswidth`, then reapplies driver/platform overrides in precedence order. Dirty-region tracking is line-based, protected by `dirty_lock`, and deferred to `fbdefio`.
