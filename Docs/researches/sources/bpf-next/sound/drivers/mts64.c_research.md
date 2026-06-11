# Research: sources/bpf-next/sound/drivers/mts64.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/mts64.c`
Purpose: ALSA rawmidi + control driver for the ESI Miditerminal 4140, using the parport subsystem for MIDI I/O and SMPTE control.

Key symbols/config: card/module arrays `index[]`, `id[]`, `enable[]`; device state in `struct mts64`; parport protocol helpers `mts64_{read,write_command,write_data,write_midi}`; SMPTE controls via ALSA kcontrols (`mts64_ctl_smpte_*`); attach/probe flow split between `parport_driver` and `platform_driver`.

Dependencies: parport core (`struct parport`, `struct pardevice`), ALSA rawmidi/control/card APIs, IRQ callback via parport callbacks rather than explicit `request_irq`.

Integration role: parport discovery creates platform devices; platform probe claims the port, verifies device presence, creates rawmidi substreams and SMPTE controls, and registers the ALSA card.

Risks/study notes: `mts64_write_midi()` changes output port but never updates `current_midi_output_port`, so the port-select command may be redundantly resent for every byte; `snd_mts64_rawmidi_output_trigger()` ignores `up` and always drains output; `mts64_device_ready()` comments say BUSY clear means ready, but the code returns success when the masked BUSY bit is nonzero, so either the comment or the logic is misleading and worth checking against hardware docs.
