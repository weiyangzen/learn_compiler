# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_encoder.c

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_encoder.c`
- Purpose: bridge-facing encoder wrapper for TIDSS display outputs.
- Important symbols/config: `struct tidss_encoder` bundles a DRM bridge, encoder, downstream connector, next bridge, and backpointer to `tidss`; `tidss_bridge_atomic_check()` captures sink/bridge input bus format and flags into `tidss_crtc_state`.
- Dependencies/integration: created from KMS setup per active output pipe; attaches an internal bridge first, then the downstream bridge chain, then a `drm_bridge_connector`.
- Risks/study notes: bus format propagation is simple-first-choice logic (`di->bus_formats[0]` fallback), so multi-format sinks depend on bridge-state negotiation; missing bus format information is a hard error.
