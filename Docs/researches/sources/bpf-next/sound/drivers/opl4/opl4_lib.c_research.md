# Research: sources/bpf-next/sound/drivers/opl4/opl4_lib.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl4/opl4_lib.c`
Purpose: low-level OPL4 access library: register I/O, external memory read/write, chip detection, resource setup, mixer/proc creation, sequencer-device creation, and combined OPL4+embedded OPL3 instantiation.

Key symbols/config: `snd_opl4_{write,read,read_memory,write_memory}`; `snd_opl4_enable_opl4()` and `snd_opl4_detect()`; constructor `snd_opl4_create()`; optional sequencer-device helper `snd_opl4_create_seq_dev()`.

Dependencies: `opl4_local.h`, direct FM/PCM port I/O, ALSA device/seq-device APIs, and `snd_opl3_create()` for the FM half.

Integration role: owns OPL4 hardware detection/resources, then creates the companion OPL3 object on the FM ports and re-enables OPL4 mode afterward.

Risks/study notes: memory block transfers happen while holding `reg_lock`; OPL4 detection depends on specific register readback semantics; the OPL4 constructor is also responsible for setting up mixer/proc and optional sequencer device, so failure paths cross several subsystems.
