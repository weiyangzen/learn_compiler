# Research: sources/bpf-next/sound/pci/oxygen/oxygen_mixer.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/oxygen_mixer.c`
Shared ALSA mixer/control implementation for DAC volume/mute, stereo upmixing, SPDIF controls, monitor paths, and AC'97 source/volume switches. Important logic includes `oxygen_update_dac_routing`, `oxygen_update_spdif_source`, control-template filtering in `add_controls`, and policy interactions that auto-mute conflicting AC'97 capture sources. Dependencies are ALSA control APIs, `cm9780.h`, and card-model callbacks; study lock usage carefully because some controls hold `mutex` while calling model hooks or AC'97 I/O.
