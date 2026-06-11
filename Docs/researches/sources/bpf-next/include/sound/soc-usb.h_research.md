# Research: sources/bpf-next/include/sound/soc-usb.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/soc-usb.h`
- Purpose: ASoC-side representation of external USB audio devices and USB offload route mapping.
- Important symbols/config: `snd_soc_usb_device` records sound-card/chip indices and per-direction PCM index arrays; `snd_soc_usb` registers a component-backed USB port with connection callbacks and a route-info callback keyed by `enum snd_soc_usb_kctl`; all APIs are conditionally stubbed under `CONFIG_SND_SOC_USB`.
- Dependencies/integration/risk: integrates USB sound connection events with an ASoC backend/offload model, including jack setup and route reporting. Study note: “route” here means card/PCM offload mapping, not a DAPM route, and the comments explicitly say capture-path support is not yet tested.
