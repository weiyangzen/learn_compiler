# Research: sources/bpf-next/sound/soc/codecs/pm4125-sdw.c

Source group: `group-004302-1e064384db68`
Grouped report: `Docs/researches/groups/group-004302-1e064384db68_research.md`

## `sources/bpf-next/sound/soc/codecs/pm4125-sdw.c`
- Purpose: SoundWire slave-side transport driver for PM4125 RX/TX endpoints; sets channel/port maps, regmap defaults, interrupt bridging, and runtime PM for the SDW-attached codec halves.
- Important symbols/config: `pm4125_sdw_{rx,tx}_ch_info`, `pm4125_dpn_prop`, `pm4125_sdw_hw_params()`, `pm4125_regmap_config`, `pm4125_slave_ops`, `pm4125_probe()`. TX side owns the CSR `regmap`; RX side exposes sink ports only.
- Dependencies/integration: depends on `pm4125.h`, SoundWire core, `wcd_*` helpers (`wcd_interrupt_callback`, `wcd_update_status`, `wcd_sdw_component_ops`), DT properties `qcom,{tx,rx}-port-mapping` and `qcom,{tx,rx}-channel-mapping`, then binds into the aggregate codec via component framework.
- Risks: `sconfig.ch_count` starts at `1` before counting active channel bits, so effective channel count semantics should be verified; `GENMASK(..., 0)` for SDW port bitmaps may include port 0 although comments say real codec ports start at 1; missing static mapping is logged but not fatal, so runtime behavior depends heavily on defaults/core mapping.
- Study notes: register access policy is explicit via `{readable,writeable,volatile}_register`; runtime suspend/resume toggles regcache-only mode and syncs on resume, which matters because TX regmap is unavailable until enumeration completes.
