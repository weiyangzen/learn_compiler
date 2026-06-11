# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6350.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm6350.c`
- Purpose: SM6350 TLMM description for a very large pin bank (`GPIO_0..GPIO_155`) plus `UFS_RESET` and two SDC buses; it is a high-density mux map with heavy debug, RF, camera, and audio coverage.
- Important symbols/configuration: `PINGROUP`, `SDC_PINGROUP`, and `UFS_RESET` are the core constructors; `sm6350_functions` includes both umbrella debug functions (`qdss_gpio`) and per-line selectors (`qdss_gpio0`..`qdss_gpio15`); `sm6350_pdc_map` is extensive; `sm6350_tlmm` sets `wakeirq_dual_edge_errata = true`, which is the standout SoC-specific quirk in this file.
- Dependencies/integration: uses the standard Qualcomm `pinctrl-msm.h` common layer and a direct `msm_pinctrl_probe()` call; integration is keyed by `qcom,sm6350-tlmm`.
- Risks: this file is especially sensitive to data-entry mistakes because many pins serve both generic and numbered QDSS roles, and some function arrays intentionally list repeated pins (`qup14`, `qup12`, `nav_pps`); the `wakeirq_dual_edge_errata` flag suggests interrupt behavior has SoC-specific caveats, so wakeirq changes should be treated carefully.
- Study notes: `ngpios = 157` includes the special `UFS_RESET`; this file is useful as a reference for richer Qualcomm pinctrl features: wakeirq errata flags, large PDC maps, per-debug-line mux functions, and broad coexistence of RF (`rffe*`), audio (`mi2s_*`, `btfm_slimbus`), camera, and QLINK muxes.
