# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_dmic.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_dmic.c`
This helper exists to brand Realtek DMIC components in `card->components`, with extra handling for RT1320/1321 SmartMic topologies. `asoc_sdw_rt_dmic_rtd_init()` special-cases `rt714` to expose `rt715-sdca`, checks whether `component->dev` is an SDW slave, and if the part ID is `0x1320/0x1321` scans all card components to count SDCA functions of type `SDCA_FUNCTION_TYPE_SMART_MIC`, appending `cfg-mics:%d`; otherwise it appends `mic:%name`. Integration depends on SDW slave registration details and SDCA function tables; risk is reliance on component/device layout and the assumption that this callback runs only once per relevant codec.
