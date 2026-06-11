# Research: sources/bpf-next/sound/soc/intel/boards/sof_maxim_common.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_maxim_common.c`
- Purpose: Shared helper library for Maxim speaker amps: MAX98373, MAX98390, MAX98357A, and MAX98360A.
- Important symbols/config: `get_num_codecs()` counts ACPI devices; MAX98373 path builds 2-speaker DAPM, derives per-device TX masks from ACPI properties, configures TDM slots, and toggles DAPM pins on playback trigger; MAX98390 path supports 2- or 4-amp setups with optional tweeter widgets/routes and 4-slot TDM masks; MAX98357A/MAX98360A path is simpler, adding a single `Spk` widget and route.
- Dependencies/integration: Exported helper functions patch caller-owned `snd_soc_dai_link`/`snd_soc_card`; uses SOF clock helpers (`sof_dai_get_bclk`, `sof_dai_get_tdm_slots`) and Intel CPU-family checks for naming compatibility.
- Risks/study notes: Many functions trust ACPI device count and properties; invalid counts only log errors in some setters, so callers must still validate runtime behavior. MAX98373 trigger logic assumes codec component `name_prefix` maps directly to DAPM pin names.
