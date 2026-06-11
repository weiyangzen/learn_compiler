# Research: sources/bpf-next/sound/soc/sof/intel/hda-dai.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-dai.c`
- Purpose: top-level DAI configuration and ALSA DAI ops wiring for HDA-era SOF platforms, including HDA-link DAIs, non-HDA IPC4 DAIs, SoundWire channel mapping, and driver-op assignment.
- Important symbols: `hda_dai_config()`, `hda_dai_hw_params()`, `hda_dai_trigger()`, `sdw_hda_dai_hw_params()`, `hda_set_dai_drv_ops()`, `hda_ops_free()`, exported DAI array `skl_dai`, and suspend helper `hda_dsp_dais_suspend()`.
- Dependencies: consumes the op tables selected in `hda-dai-ops.c`, IPC4 copier/TLV structures, NHLT helpers, HDA ext stream APIs, and topology widget metadata.
- Integration role: it binds DAI driver entries to the right ALSA ops at runtime and performs the actual SOF/host/channel programming during hw_params/trigger/free.
- Risks/study notes: runtime selection mixes string matching on DAI names, IPC type, and hardware version; `hda_use_tplg_nhlt` changes whether IPC4 uses BIOS NHLT or topology-supplied data; SoundWire path duplicates DMA TLV config across multiple CPU DAIs in the same link.
