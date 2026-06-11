# Research: sources/bpf-next/drivers/pinctrl/cix/pinctrl-sky1.c

Source group: `group-002997-d0649589d596`
Grouped report: `Docs/researches/groups/group-002997-d0649589d596_research.md`

## `sources/bpf-next/drivers/pinctrl/cix/pinctrl-sky1.c`
Defines the CIX Sky1 pinctrl driver’s SoC data: large static function-group string tables plus two `sky1_pin_desc` arrays, `sky1_pinctrl_s5_pads` and `sky1_pinctrl_pads`, covering separate S5 and S0 pin domains with fixed numeric pin IDs and alternate-function names. Integration is minimal and table-driven: `of_match` selects either `sky1_pinctrl_s5_info` or `sky1_pinctrl_info`, `sky1_pinctrl_probe()` forwards to `sky1_base_pinctrl_probe()`, and PM hooks call `pinctrl_force_sleep/default`; main risks are DT/firmware name mismatches, empty function groups representing non-muxable pads, and the ABI sensitivity of hard-coded pin numbers and compatible strings.
