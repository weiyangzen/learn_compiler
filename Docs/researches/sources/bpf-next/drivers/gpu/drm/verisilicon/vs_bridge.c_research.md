# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_bridge.c`
- Purpose: implements Verisilicon output bridge glue for two downstream interface types, DPI and DP, and programs output-side registers through regmap.
- Important symbols: `vsdc_dp_supported_fmts[]` maps Linux media-bus formats to hardware DP config encodings; `vs_bridge_enable_common()` programs polarity/enable/run bits; `vs_bridge_atomic_enable_dpi()` and `..._dp()` specialize per interface; `vs_bridge_init()` discovers downstream bridge topology and constructs encoder/bridge/connector objects.
- Dependencies/integration: uses OF graph (`of_graph_get_remote_node`, `devm_drm_of_get_bridge`), DRM bridge atomic bus-format negotiation, regmap writes into `vs_bridge_regs.h`, and ties each bridge to a `vs_crtc`.
- Risks/study notes: DPI output is currently hardcoded to RGB888 only; DP format validation is explicit and conservative. Interface detection assumes port numbering plus endpoint IDs match `VSDC_OUTPUT_INTERFACE_*`, so DT schema compatibility is critical.
