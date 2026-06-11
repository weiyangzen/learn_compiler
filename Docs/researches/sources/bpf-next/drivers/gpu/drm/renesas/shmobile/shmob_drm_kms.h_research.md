# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.h`
- Purpose: publishes SH Mobile format metadata and KMS init entry point.
- Important symbols: `struct shmob_drm_format_info` with `lddfr`, `ldbbsifr`, `ldddsr`, and `bpp`; helper macro `shmob_drm_format_is_yuv()`.
- Dependencies/configuration: couples high-level fourcc handling to LCDC-specific register encodings.
- Integration role: shared format contract between framebuffer validation and plane programming code.
- Risks: the compact struct hides significant hardware semantics in opaque register fragments, so misuse requires cross-reading with call sites and register definitions.
- Study notes: `lddfr` being the YUV discriminator is the key shortcut when tracing format-dependent behavior.
