# Research: sources/bpf-next/sound/usb/caiaq/midi.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/midi.c`
- Purpose: rawmidi support for caiaq devices over the EP1 command channel.
- Important symbols: trigger handlers register active input/output substreams; `snd_usb_caiaq_midi_send()` frames output as `EP1_CMD_MIDI_WRITE`, port `0`, length, payload; `snd_usb_caiaq_midi_handle_input()` feeds ALSA from EP1 replies; `snd_usb_caiaq_midi_output_done()` continues queued transmission.
- Dependencies/config: depends on shared `snd_usb_caiaqdev`, EP1 bulk out URB embedded in `device.c`, and device spec counts for port creation.
- Integration role: MIDI subsystem initialized conditionally based on `spec.num_midi_in/out`.
- Risks: active substream pointers and `midi_out_active` are not visibly locked; only port 0 is used in output framing even though multiple MIDI ports are possible in `snd_rawmidi_new()`.
- Study notes: send path reuses the single shared `midi_out_urb` allocated in `init_card()`.
