# Research: sources/bpf-next/sound/pci/ymfpci/ymfpci.c

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pci/ymfpci/ymfpci.c`
- Purpose: PCI probe/front-end for Yamaha YMF724/740/744/754 cards, including legacy FM/MPU/gameport resource setup and registration of PCM/mixer/timer helpers.
- Important symbols/configuration: module params `fm_port[]`, `mpu_port[]`, optional `joystick_port[]`, `rear_switch[]`; PCI ID table `snd_ymfpci_ids`; optional gameport helpers guarded by `SUPPORT_JOYSTICK`.
- Dependencies: ALSA OPL3, MPU-401, and functions implemented in `ymfpci_main.c` like `snd_ymfpci_create()`, `snd_ymfpci_pcm*()`, `snd_ymfpci_mixer()`, `snd_ymfpci_timer()`.
- Integration role: computes card naming/model, programs legacy PCI config registers for FM/MPU/joystick, invokes the core create path, then layers PCM/SPDIF/4ch/mixer/timer/rawmidi/OPL3/gameport features on top.
- Risks: `card->longname` is formatted before `snd_ymfpci_create()` initializes `chip->reg_area_phys` and `chip->irq`, so the early longname contents are likely stale/bogus; legacy I/O port handling differs significantly between 724/740 and 744/754 generations; probe uses a static `dev` index, so module parameter mapping depends on discovery order.
- Study notes: this file is mostly about legacy compatibility plumbing; the actual DSP/PCM engine, mixer controls, firmware, and PM behavior live in `ymfpci_main.c`.
