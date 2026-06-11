# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_9_1_sar2130p.h

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_9_1_sar2130p.h`
Purpose: SAR2130P MDSS 9.1 catalog, closely derived from SM8550 with one notable perf-policy difference.

Important symbols/configuration: hardware inventory is effectively the SM8550 shape; `sar2130p_perf_data.cdp_cfg` disables both read/write CDP entries (`0,0`), unlike the enabled CDP settings in neighboring files; VBIF remains `sm8550_vbif`.

Dependencies: same shared sblocks/QoS tables as SM8550, plus shared 9.x resource layout.

Integration role: exposes a hardware layout compatible with SM8550-style runtime code but changes bus/cache policy through the perf config.

Risks: the disabled CDP configuration is easy to miss because most other fields are copied from SM8550; blindly sharing perf assumptions across 9.x parts would be wrong here.

Study notes: this file is a good example of why the perf tables matter independently of the visible block counts.
