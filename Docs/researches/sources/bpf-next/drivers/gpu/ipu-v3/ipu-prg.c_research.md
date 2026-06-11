# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-prg.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-prg.c`
- PRG driver that fronts selected display IDMAC channels with PRE-backed preprocessing, buffer address rewriting, modifier handling, and runtime-PM-managed register programming.
- Important symbols are `ipu_prg_lookup_by_phandle()`, `ipu_prg_present()`, `ipu_prg_format_supported()`, `ipu_prg_channel_configure()/disable()`, and the fixed IPU-to-PRG channel mapping in `ipu_prg_ipu_to_prg_chan()`. PRE allocation/muxing happens in `ipu_prg_get_pre()`.
- Integration role is an optional DRM-only augmentation for i.MX6QP-class display paths. Risks/study notes: channel-to-PRE routing is rigid and board-mux-sensitive via IOMUXC GPR bits; `ipu_prg_channel_configure()` assumes atomic/serialized callers and updates active channels in place; PM/polling paths do not visibly inspect `pm_runtime_get_sync()` or `readl_poll_timeout()` failure returns beyond best effort.
