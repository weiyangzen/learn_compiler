# Research: sources/bpf-next/sound/drivers/mtpav.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/mtpav.c`
Purpose: ALSA rawmidi driver for the MOTU MidiTimePiece AV over a PC parallel port, including input IRQ handling, output timer-driven draining, and port naming/mapping for local, remote, computer, ADAT, and broadcast endpoints.

Key symbols/config: module params `index`, `id`, `port`, `irq`, `hwports`; core state in `struct mtpav`/`struct mtpav_port`; low-level port access via `snd_mtpav_getreg`, `snd_mtpav_send_byte`, `snd_mtpav_read_bytes`; ALSA hooks in `snd_mtpav_{input,output}_{open,close,trigger}`; platform bootstrap in `alsa_card_mtpav_init`.

Dependencies: Linux platform/IO/IRQ/timer APIs, direct `inb/outb` parallel-port register access, ALSA rawmidi/card APIs.

Integration role: builds one platform driver/device pair, allocates rawmidi substreams, maps subdevice numbers to MTP hardware port selectors, enables parallel-port IRQs for input and a software timer for output pacing.

Risks/study notes: several visible edge cases deserve scrutiny: `translate_subdevice_to_hwport()` ADAT check uses `chip->num_ports + MTPAV_PIDX_ADAT` while naming/counting logic uses `chip->num_ports * 2 + ...`; `snd_mtpav_set_name()` hard-codes `>= 8` for remote ports instead of `>= chip->num_ports`; `snd_mtpav_output_trigger()` tests `MTPAV_MODE_OUTPUT_TRIGGERED` before setting it, which looks inverted and could break timer refcounting.
