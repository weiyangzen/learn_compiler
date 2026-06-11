# Research: sources/bpf-next/drivers/gpu/drm/i915/display/g4x_dp.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_dp.c`
- Purpose: Main DisplayPort/eDP implementation for pre-DDI Intel platforms (`G4x`, `ILK`, `SNB`, `IVB`, `VLV`, `CHV`), covering clock selection, register programming, enable/disable sequencing, link training hooks, audio, hotplug, and encoder construction.
- Important symbols/configuration: platform DPLL tables (`g4x_dpll`, `pch_dpll`, `vlv_dpll`, `chv_dpll`), `vlv_get_dpll()`, `intel_dp_prepare()`, `ilk_edp_pll_on/off()`, `g4x_dp_port_enabled()`, `intel_dp_get_config()`, `intel_enable_dp()/intel_disable_dp()`, per-platform link-train setters, per-platform signal level programming, hotplug helpers, and `g4x_dp_init()`.
- Dependencies: extensive coupling to the i915 display stack: register access (`intel_de_*`), power domains/PPS, AUX/link training, PHY helpers, audio, hotplug, backlight, transcoder state, VBT lookup, connector allocation, and encoder lifecycle helpers.
- Integration role: this is the platform-specific glue that instantiates a DP encoder and binds the right callbacks for each hardware family. `g4x_dp_init()` selects platform-specific `pre_enable/enable/post_disable`, signal-level logic, max voltage/pre-emphasis limits, hotplug live-state source, and AUX channel.
- Risks: heavy platform branching means sequence bugs are easy to introduce; some paths rely on hardware workarounds and exact ordering/delays; DP register field meanings differ between CPU/PCH generations; wrong pipe/port routing can cause underruns or training failure.
- Study notes: read this in layers: 1. DPLL choice, 2. DP register composition in `intel_dp_prepare()`, 3. enable/disable sequencing, 4. training/signal-level backend selection in `g4x_dp_init()`. The file is effectively a dispatch hub for older DP hardware generations.
