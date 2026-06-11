# Research: sources/bpf-next/sound/soc/amd/acp/acp-sdw-sof-mach.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-sdw-sof-mach.c`
- Purpose: SOF-stack SoundWire machine driver, structurally parallel to the legacy SDW machine driver.
- Important symbols: `platform_component[]` defaults to PCI-like SOF platform name `0000:04:00.5`; `create_sdw_dailink()` and `create_dmic_dailinks()` build SOF-facing BEs using CPU names like `SDW%d Pin%d` and DMIC CPU name `acp-sof-dmic`; `mc_probe()` builds and registers the `amd-soundwire` card.
- Dependencies/integration: uses the same `asoc_sdw_*` helper library and `get_acp63/70_cpu_pin_id()` mapping helpers, but targets SOF backend naming and `mach->mach_params`.
- Risks: the same suspicious `ffs(sof_end->link_mask - 1)` pattern appears here; `platform_component` is global mutable state and comments note probe may override its name, so multiple-device assumptions deserve scrutiny.
- Study notes: compared with the legacy SDW driver, the main differences are platform component naming and DMIC enablement also honoring `mach_params->dmic_num`.
