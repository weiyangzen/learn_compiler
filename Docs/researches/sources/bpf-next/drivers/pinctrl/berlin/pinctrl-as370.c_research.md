# Research: sources/bpf-next/drivers/pinctrl/berlin/pinctrl-as370.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/pinctrl-as370.c`
Purpose: Synaptics AS370 pinctrl driver implemented on top of the Berlin core abstractions. Important symbols: `as370_soc_pinctrl_groups[]` describes the single SoC pinctrl domain; `as370_pinctrl_probe()` mirrors BG4CT by creating an MMIO regmap and delegating to `berlin_pinctrl_probe_regmap()`. Dependencies/integration: uses `berlin.h` macros, `REGMAP_MMIO`, and compatible `syna,as370-soc-pinctrl`. Risks: like BG4CT, correctness depends on the table matching hardware mux encodings; no separate system-manager domain is present in this visible subset. Study notes: despite being branded differently, this is structurally another Berlin-table frontend.
