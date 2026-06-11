# Research: sources/bpf-next/sound/soc/intel/avs/boards/dmic.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/boards/dmic.c`
Purpose: generic DMIC board exposing two capture-only back ends, regular DMIC and wake-on-voice. Important symbols are `SND_SOC_DAILINK_DEF(dmic_pin/dmic_wov_pin)`, `avs_create_dai_links()`, and the simple DAPM mic route. Dependencies are AVS-provided `codec_name` platform data and the generic `dmic-hifi` codec DAI. Integration role: board selection creates the DMIC codec device and passes its device name here so the machine driver can stitch AVS CPU DAIs to the statically enumerated DMIC codec. Risks/study notes: `memcpy(&dl[1], &dl[0], ...)` intentionally clones link defaults; changes to per-link ownership/lifetime need care because platform and codec component storage are shared.
