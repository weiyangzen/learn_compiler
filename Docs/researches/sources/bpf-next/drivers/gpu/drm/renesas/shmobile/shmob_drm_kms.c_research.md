# Research: sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.c

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.c`
- Purpose: SH Mobile mode-setting assembly and framebuffer policy, including format metadata, framebuffer validation, and creation of CRTC/encoder/connector objects.
- Important symbols: `shmob_drm_format_infos[]` maps fourccs to LCDC register encodings and byte-swap rules; `shmob_drm_fb_create()` validates pitch/alignment and YUV chroma pitch relationships; `shmob_drm_modeset_init()` wires together the display objects and mode config.
- Dependencies/configuration: depends on DRM mode config and GEM framebuffer helpers plus register definitions from `shmob_drm_regs.h`.
- Integration role: provides the format-policy layer and initializes the single-pipeline KMS topology.
- Risks: YUV validation is narrowly tailored to the listed packed/semi-planar formats; unsupported formats fail at FB creation time rather than later plane checks.
- Study notes: format entries carry hardware register values directly, so this table is the fastest way to understand supported pixel layouts.
