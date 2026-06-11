# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-340.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-340.c`
- Purpose: TFE/VFE 340 backend implementing a stripped-down RDI pipeline with direct bus-client control, reg-update tracking by interface, and subgroup-based buffer-done IRQ decode.
- Important symbols: `enum tfe_iface`, `enum tfe_subgroups`, `RDI_WM(n)`, and the line/interface mapping tables; `vfe_wm_start()` configures TFE bus clients for frame-based plain64 output; `vfe_isr()` handles reset done, bus write IRQs, subgroup buffer completions, and violation logging.
- Dependencies/integration: exported via `vfe_ops_340`; expects the generic VFE core to use `vfe_enable_v2()`/`vfe_disable()` and `vfe_buf_done()`; line-to-interface translation is local to this backend.
- Risks/study notes: this file is clearly RDI-centric despite having PIX mappings; the video-op constant is named `vfe_video_ops_520`, which is harmless but confusing in a 340 backend; `__iface_to_line()`/`__subgroup_to_line()` silently return fallback values on invalid input, so mis-mapped IRQ bits degrade into generic line handling rather than hard failure.
