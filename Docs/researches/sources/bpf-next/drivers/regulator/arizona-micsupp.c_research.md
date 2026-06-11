# Research: sources/bpf-next/drivers/regulator/arizona-micsupp.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/arizona-micsupp.c`
- Microphone-bias/charge-pump-backed supply driver for Arizona and Madera codecs. It registers `MICVDD` and synchronizes codec DAPM state with regulator enable/bypass state.
- Key pieces are `struct arizona_micsupp`, `arizona_micsupp_check_cp()` work item, the two voltage-range variants (`arizona_micsupp` vs `arizona_micsupp_ext`), and common init that parses an optional `micvdd` child node.
- Dependencies include parent MFD regmap and DAPM context (`snd_soc_dapm_context`), regulator core, OF/platform data, and workqueues.
- Integration role: enable/disable/bypass paths wrap the generic regmap helpers and schedule deferred DAPM synchronization so the “MICSUPP” pin is force-enabled only when charge-pump mode is active and not bypassed.
- Risks/quirks: DAPM state is updated asynchronously via workqueue rather than inline; probe unconditionally clears bypass in hardware to default to regulated mode; parent platform data overrides OF defaults if present.
- Study notes: this driver bridges Linux regulator state and ASoC power-graph state, so its interesting logic is integration with DAPM rather than voltage programming itself.
