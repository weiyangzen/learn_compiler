# Research: sources/bpf-next/sound/pci/oxygen/xonar_cs43xx.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_cs43xx.c`
Model driver for Xonar D1/DX-class boards using CS4398 + CS4362A DACs and CS5361 ADC. It implements I2C shadow-register programming, board init/cleanup/resume, DAC rate-family updates, volume/mute/filter controls, front-panel switching, and an `oxygen_model` describing routing and AC'97 interaction. Dependencies include `xonar_lib.c`, `cm9780.h`, codec headers, and shared mixer/PCM core; main risks are split state across two DAC types and GPIO/AC'97 coordination for input routing.
