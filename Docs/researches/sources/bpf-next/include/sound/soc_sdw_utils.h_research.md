# Research: sources/bpf-next/include/sound/soc_sdw_utils.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/soc_sdw_utils.h`
Purpose: shared SoundWire ASoC machine-driver declarations for codec discovery, endpoint parsing, dailink construction, and per-codec init/exit hooks. Important symbols: `asoc_sdw_codec_info`, `asoc_sdw_dai_info`, `asoc_sdw_mc_private`, quirk bits like `SOC_SDW_CODEC_SPKR`/`SOC_SDW_SIDECAR_AMPS`, and many codec-specific init/rtd-init prototypes; depends on core ASoC and ACPI SoundWire descriptors. Integration role: this is the contract layer between generic SoundWire machine-card code and vendor codec helpers; visible risks are the duplicated `asoc_sdw_prepare()` prototype and heavy quirk/callback coupling that can make configuration errors silent.
