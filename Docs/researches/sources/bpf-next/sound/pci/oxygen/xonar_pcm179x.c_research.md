# Research: sources/bpf-next/sound/pci/oxygen/xonar_pcm179x.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_pcm179x.c`
Largest Xonar model driver, covering PCM1796/PCM1792A-based boards such as D2/D2X, HDAV1.3, ST/STX/STX II, and Xense, with optional CS2000 clocking and HDMI support. It abstracts DAC transport over SPI/I2C, maintains shadow registers for PCM1796 and CS2000, detects daughterboards, programs board-specific GPIO/topology, manages headphone gain offsets and output selection, exposes extra ALSA controls, and fills several `oxygen_model` variants selected by subsystem ID. Dependencies are extensive (`xonar.h`, `xonar_lib.c`, `xonar_hdmi.c`, `cm9780.h`, `pcm1796.h`, `cs2000.h`); major risks are board-matrix complexity, stateful per-model branching, and special cases like broken I2C or H6 daughterboard paths that disable normal mixer semantics.
