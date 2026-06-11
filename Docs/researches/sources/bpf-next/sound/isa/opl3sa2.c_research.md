# Research: sources/bpf-next/sound/isa/opl3sa2.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/opl3sa2.c`
- Purpose: ALSA ISA/PnP driver for Yamaha OPL3-SA2/SA3 compatible soundcards, combining WSS PCM, MPU-401, OPL3 synth, and chip-specific mixer/power management.
- Important symbols: `struct snd_opl3sa2`, low-level control-port accessors, `snd_opl3sa2_detect()`, `snd_opl3sa2_interrupt()`, mixer helpers (`snd_opl3sa2_get/put_single/double`), `snd_opl3sa2_probe()`, ISA and PnP probe paths.
- Important configuration: module params for control/WSS/FM/MIDI ports, IRQ, DMA, `opl3sa3_ymode`; register indices `OPL3SA2_*` and power states `OPL3SA2_PM_D0/D3`.
- Dependencies: ALSA WSS core, MPU401, OPL3, control/TLV APIs, ISA/PnP frameworks, Linux PM.
- Integration role: wraps the Yamaha control chip around generic WSS/OPL3/MPU building blocks, provides extra mixer controls and hardware-volume notifications, and restores chip register state on resume.
- Risks: the driver caches register state in `ctlregs` and uses it as truth for mixer get/put, so any hardware-side changes outside the driver are only partially visible. Detection relies on register write/readback heuristics and hard-coded resource assumptions.
- Study notes: the file is split cleanly into control-port abstraction, detection/init, ALSA mixer overlay, and bus-specific probe code.
