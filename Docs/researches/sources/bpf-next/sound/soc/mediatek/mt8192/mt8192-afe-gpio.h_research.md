# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-gpio.h

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-gpio.h`
- Small interface header exposing GPIO init and per-DAI request APIs.
- Dependencies are intentionally minimal: only forward-declares `struct device`.
- Integration role: used by platform and DAI code to avoid direct knowledge of the internal pinctrl tables.
- Study note: the API shape shows GPIO control is keyed by `dai` plus `uplink`, not by pin name, which keeps DAPM event code simple.
