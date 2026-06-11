# Research: sources/bpf-next/sound/soc/amd/acp/acp-sdw-legacy-mach.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-sdw-legacy-mach.c`
- Purpose: legacy-stack SoundWire machine driver for AMD ACP63/70-era platforms.
- Important symbols: DMI quirk machinery (`soc_sdw_quirk_table`, `quirk_override`, `log_quirks()`); `create_sdw_dailink()`/`create_sdw_dailinks()` build backend SoundWire links dynamically from parsed endpoints; `create_dmic_dailinks()` optionally appends an ACP DMIC backend; `mc_probe()` allocates `asoc_sdw_mc_private`, builds the card, and registers it.
- Dependencies/integration: depends on `soc_amd_sdw_common.h` pin-ID helpers, `sound/soc_sdw_utils` helpers (`asoc_sdw_*`), and exported codec info/sidecar hooks from the SoundWire utility layer.
- Risks: `get_acp63_cpu_pin_id(ffs(soc_end->link_mask - 1), ...)` and the ACP70 equivalent look suspicious because the `- 1` is inside `ffs()` rather than after it; CPU component population only writes `cpus->dai_name` once even when `num_cpus > 1`, so the code assumes a single CPU DAI per constructed BE; global `codec_info_list[i].amp_num` is reset in probe, so card instances share mutable global accounting.
- Study notes: this file is mostly orchestration around generic SoundWire helpers; the platform-specific ACP content is the CPU pin mapping and optional ACP DMIC BE.
