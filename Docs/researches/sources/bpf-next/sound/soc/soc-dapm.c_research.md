# Research: sources/bpf-next/sound/soc/soc-dapm.c

Source group: `group-004385-6798c7e9c0ab`
Grouped report: `Docs/researches/groups/group-004385-6798c7e9c0ab_research.md`

## `sources/bpf-next/sound/soc/soc-dapm.c`
- Purpose: implements Dynamic Audio Power Management graph construction, route/control binding, endpoint/path reachability analysis, widget power sequencing, bias transitions, and DAI-widget linking.
- Important symbols: `struct snd_soc_dapm_context`; graph invalidation/reachability helpers like `dapm_widget_invalidate_paths()`, `dapm_is_connected_*_ep()`; sequencing engine `dapm_power_widgets()` plus `dapm_seq_run()`; widget/control creation APIs `snd_soc_dapm_new_control*()`, `snd_soc_dapm_add_routes()`, `snd_soc_dapm_new_widgets()`.
- Configuration/state: `dapm_up_seq[]`/`dapm_down_seq[]` encode power ordering by widget type; widget fields such as `power`, `new_power`, `connected`, `force`, `is_ep`, `is_supply`, `ignore_suspend`, `subseq` drive graph behavior; bias policy is split between context-local `idle_bias` and card/component callbacks.
- Dependencies: depends on component register IO helpers, ALSA kcontrols, PM runtime, regulators/clks/pinctrl, async execution, and DAI helpers from `soc-dai.c`; emits ASoC tracepoints and optional debugfs/sysfs views.
- Integration role: this is the runtime graph engine behind stream start/stop, pin switch changes, mixer/mux control updates, and suspend/resume; it also synthesizes DAI link widgets for codec-to-codec links and connects CPU/codec DAI widgets via route maps from `soc-core.c`.
- Risks: graph correctness relies on careful cache invalidation of endpoint counts; dynamic-path rules reject unsupported demux<->mux/mixer control topologies; power sequencing combines async bias changes with coalesced register writes, so ordering bugs can cause pops or stale power; many operations assume the proper DAPM/card mutex is already held.
- Study notes: start with `dapm_power_widgets()` to see the whole state machine, then `snd_soc_dapm_add_route()`/`dapm_add_path()` for graph construction, then `snd_soc_dapm_put_volsw()` and `snd_soc_dapm_put_enum_double()` to see how user control changes propagate into route connectivity and re-powering.
