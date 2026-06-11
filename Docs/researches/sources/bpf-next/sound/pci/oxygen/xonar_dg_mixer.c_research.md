# Research: sources/bpf-next/sound/pci/oxygen/xonar_dg_mixer.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_dg_mixer.c`
Mixer/control layer for Xonar DG/DGX. It defines ALSA controls for analog output mode, headphone volume/mute, per-source capture gains, capture source selection, and ADC HPF freeze; applies these by mutating the `dg` shadow state and writing CS4245/GPIO state. Integration depends on `xonar_dg.c` helpers and shared Oxygen routing; study note: several controls change both codec registers and global playback routing, so user-visible mixer operations have nonlocal effects.
