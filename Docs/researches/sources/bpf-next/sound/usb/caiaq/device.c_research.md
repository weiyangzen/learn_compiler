# Research: sources/bpf-next/sound/usb/caiaq/device.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/device.c`
- Purpose: central device/card lifecycle for the caiaq driver, owning EP1 command handling, capability discovery, startup quirks, and subsystem initialization.
- Important symbols: `snd_usb_id_table[]` enumerates supported products; `usb_ep1_command_reply_dispatch()` demuxes async EP1 replies into spec/audio-param/MIDI/input/control paths; `snd_usb_caiaq_send_command*()` and `snd_usb_caiaq_set_audio_params()` define the EP1 command protocol; `setup_card()` applies product quirks then initializes audio/MIDI/input/control; `create_card()/init_card()/snd_probe()/snd_disconnect()` manage ALSA card and URBs.
- Dependencies/config: depends on ALSA core, USB bulk URBs, submodules `audio`, `midi`, `control`, optional `input`, and `snd_usb_audio` base struct from `../usbaudio.h`.
- Integration role: main coordinator and state owner for all caiaq device functions.
- Risks: command protocol is synchronous only by waitqueues and shared reply state (`spec_received`, `audio_parm_answer`); failure after `snd_card_register()` but before control init can leave partially visible devices; uses interface altsetting `0 -> 1` unconditionally.
- Study notes: card registration happens before control creation, unlike 6Fire; EP1 is both control command transport and async event/midi reply channel.
