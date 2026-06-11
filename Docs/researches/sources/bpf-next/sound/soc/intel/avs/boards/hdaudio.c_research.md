# Research: sources/bpf-next/sound/soc/intel/avs/boards/hdaudio.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/boards/hdaudio.c`
Purpose: generic HD-audio machine driver that turns enumerated HDA codec PCMs into ASoC back ends, including HDMI mapping. Key pieces are dynamic link creation from `codec->pcm_list_head`, the temporary `probing_link` whose `.init` adds real runtimes, and `avs_card_late_probe()` that maps topology HDMI FE PCMs back into `hda_pcm`. Dependencies include HDA codec core structures, `hda_codec_probe_complete()`, and AVS platform data carrying the live `struct hda_codec *`. Integration role: this is the ASoC-facing wrapper for legacy HDA codecs behind the AVS controller. Risks/study notes: it depends on the codec device still being registered when probe runs; the file as shown is missing a semicolon after `module_platform_driver(avs_hdaudio_driver)`, which would be build-critical if unchanged upstream.
