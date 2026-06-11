# Research: sources/bpf-next/sound/pci/oxygen/xonar_lib.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_lib.c`
Shared helper implementation for multiple Xonar models. It handles delayed output enable/disable, external-power loss detection through GPIO/GPI interrupt hooks, CS53x1 ADC clock-mode GPIO programming, and a generic GPIO-backed ALSA switch helper. Integration role is support glue for `xonar_cs43xx.c` and `xonar_pcm179x.c`; the clearest behavioral risk is that power-loss detection only logs and leaves a `TODO` for stopping active PCMs.
