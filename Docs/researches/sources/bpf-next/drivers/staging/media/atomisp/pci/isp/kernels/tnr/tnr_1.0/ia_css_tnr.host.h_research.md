# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr.host.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr_1.0/ia_css_tnr.host.h`
Host-side API surface for Temporal Noise Reduction: declares default config, encode/dump/debug helpers, ISP config translation, binary/frame-driven configure entrypoints, and DMEM state init. Important symbols are `default_tnr_config`, `ia_css_tnr_encode()`, `ia_css_tnr_config()`, `ia_css_tnr_configure()`, and `ia_css_init_tnr_state()`. It depends on binary/frame types plus TNR param/state/type headers, so this is the integration boundary between public CSS config and ISP parameter/state layouts; study the matching `.c` for actual validation because this header itself exposes size-based APIs without documenting bounds.
