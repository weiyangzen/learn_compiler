# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-4-7.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-vfe-4-7.c`
- Purpose: gen1 VFE v4.7 backend, structurally similar to v4.1 but with split module-enable registers, realign-buffer support, different QoS/DS presets, and updated bus command layouts.
- Important symbols: `vfe_ops_gen1_4_7`/`vfe_ops_4_7`; `vfe_set_xbar_cfg()` and `vfe_set_realign_cfg()` add explicit handling for planar NV formats versus packed YUV; `vfe_set_qos()` and `vfe_set_ds()` program fixed bridge/distribution settings.
- Dependencies/integration: uses the same generic gen1 framework as v4.1, but with v4.7-specific register maps and buffer/realign behavior.
- Risks/study notes: many helpers are near-clones of adjacent VFE generations, so reviewing deltas versus v4.8 is the fastest way to understand what actually changed; `vfe_set_cgc_override()` is empty, implying clock-gating tweaks are either unnecessary or unimplemented in this backend.
