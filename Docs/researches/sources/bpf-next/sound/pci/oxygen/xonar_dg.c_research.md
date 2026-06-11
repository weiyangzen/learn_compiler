# Research: sources/bpf-next/sound/pci/oxygen/xonar_dg.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_dg.c`
Hardware-control half of the Xonar DG/DGX driver. It manages CS4245 over SPI with full shadow-save/load, initializes GPIO output routing and delayed speaker enable, updates DAC/ADC sample-rate family and MCLK fields, remaps DAC routing for the DG jack topology, and exports suspend/resume helpers. Integration is completed by `xonar_dg_mixer.c`; risks are long anti-pop delays, reliance on shadow coherency, and unusual playback rerouting that also changes mute bits.
