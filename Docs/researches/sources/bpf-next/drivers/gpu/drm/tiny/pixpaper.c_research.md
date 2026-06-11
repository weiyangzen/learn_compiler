# Research: sources/bpf-next/drivers/gpu/drm/tiny/pixpaper.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/pixpaper.c`
- Purpose: DRM SPI driver for a PIXPAPER color e-ink panel, manually translating XRGB8888 framebuffer content into the controller’s packed 2-bit-per-pixel wire format and issuing a long reverse-engineered init/update sequence.
- Important symbols/config: Large sets of `PIXPAPER_CMD_*` and register-field macros document the controller protocol, including many explicitly “unknown” values derived from userspace examples. `pixpaper_panel_hw_init()` serializes the complete power/config sequence. `pack_pixels_to_byte()` maps RGBA colors into 2-bit panel values using channel thresholds.
- Dependencies: SPI, `reset`/`busy`/`dc` GPIOs, GEM shmem shadow-plane helpers, fbdev shmem, and direct polling of a busy pin for pacing.
- Integration role: Probe performs low-level panel init before constructing a custom DRM pipeline with a fixed mode (`122x250` visible, `128`-wide controller buffer). Plane updates stream a full frame over SPI and then trigger power-on + refresh commands.
- Risks/study notes: Color mapping comments and code disagree: the comment says `00=White, 01=Black`, but the threshold logic appears to encode dark pixels as `00` and bright pixels as `01`; this deserves verification against actual panel semantics. Update path ignores damage and always pushes the entire frame. Busy-wait loops are synchronous and can be slow.
