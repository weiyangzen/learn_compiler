# Research: sources/bpf-next/sound/soc/intel/boards/cht_bsw_nau8824.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/cht_bsw_nau8824.c`
- **Purpose:** Cherrytrail/Braswell machine driver for the NAU8824 codec using DSP_B/TDM-style SSP2 framing and codec-side jack detection.
- **Important symbols/config:** `cht_aif1_hw_params()` sets codec FS clock mode and FLL based on runtime sample rate; `cht_codec_init()` creates a four-button headset jack and passes it to `nau8824_enable_jack_detect()`; `cht_codec_fixup()` forces 48 kHz stereo 24-bit and programs codec-side TDM slots.
- **Dependencies:** ASoC core, NAU8824 codec API, input key mappings, Atom SST DPCM helpers.
- **Integration role:** Standard Cherrytrail/Braswell template: two FE links plus one SSP2 BE, with card naming switching for SOF parentage and codec-provided `components()` metadata.
- **Risks:** TDM slot programming is applied to the codec DAI rather than the CPU DAI here; that is fine if the CPU side defaults match, but it is a coupling point. No visible board-quirk table means this source assumes a relatively fixed hardware layout.
- **Study notes:** Compared with the RT5645/MAX98090 files, this driver is compact and mostly codec-centric.
