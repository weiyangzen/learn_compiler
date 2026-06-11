# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_utils.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_utils.c`
This is the central SoundWire machine-driver registry and plumbing layer. `codec_info_list[]` is the core configuration database mapping vendor/part/version/ACPI IDs to DAIs, widgets, controls, quirks, sidecar hooks, aux devices, and init/rtd_init/exit/ops callbacks; the rest of the file provides lookup helpers (`asoc_sdw_find_codec_info_*`), runtime init (`asoc_sdw_rtd_init()`), generic stream wrappers (`startup/prepare/trigger/hw_params/hw_free/shutdown`), device-name generation, late-probe/exit loops, DAI-link constructors, endpoint counting/parsing, and SDCA endpoint presence checks. Integration spans ASoC, SoundWire, ACPI endpoint metadata, and codec-specific helper files; the main risks are shared mutable global state inside `codec_info_list` (`rtd_init_done`, `codec_card_late_probe`, amp counts, etc.), late-probe callbacks being iterated globally rather than per-card usage, and substantial dependence on BIOS/firmware metadata matching the hard-coded DAI tables and widget names.
