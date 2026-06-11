# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_txp.c

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_txp.c`
- Purpose: TXP/MOP/MOPLET writeback implementation, modeled as a VC4 CRTC with a virtual encoder and DRM writeback connector.
- Important symbols/deps: TXP register definitions, `drm_fmts[]` to `txp_fmts[]` mapping, connector `atomic_check/commit`, encoder disable path, IRQ completion handler, SoC-specific `vc4_txp_data` tables, and component bind/probe plumbing; depends on DRM writeback, DMA fb helpers, and vc4 HVS/CRTC helpers.
- Risks/study notes: writeback validation is strict (framebuffer must match mode dimensions and have 16-byte-aligned pitch); disable polls `TXP_BUSY` for up to 1s after `TXP_ABORT`; per-SoC quirks like `supports_40bit_addresses` and `size_minus_one` materially change register programming.
