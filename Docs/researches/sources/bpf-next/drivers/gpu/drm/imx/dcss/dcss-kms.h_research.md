# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-kms.h

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-kms.h`
- Purpose: local type declarations for the DCSS DRM objects.
- Important symbols/config: `struct dcss_plane` adds `ch_num`; `struct dcss_crtc` tracks three planes, IRQ number, and `disable_ctxld_kick_irq`; `struct dcss_kms_dev` embeds `drm_device`, CRTC, encoder, connector.
- Dependencies: DRM core types and opaque DCSS-specific init functions.
- Integration role: shared contract between `dcss-kms.c`, plane code, and the unseen CRTC implementation.
- Risks: header exposes internal layout assumptions such as exactly three planes/channels.
- Study note: `ch_num` is the link between DRM plane z-order and DCSS hardware channel programming.
