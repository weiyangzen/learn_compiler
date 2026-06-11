# Research: sources/bpf-next/drivers/usb/gadget/function/f_midi.c

Source group: `group-003416-2bd1f76225cb`
Grouped report: `Docs/researches/groups/group-003416-2bd1f76225cb_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_midi.c`
- Purpose: USB MIDI 1.0 gadget function that bridges USB MIDI streaming endpoints to ALSA rawmidi substreams.
- Core state: `struct f_midi` holds the `usb_function`, USB endpoints, ALSA card/rawmidi objects, per-port substream bindings, request FIFO, work item, and variable-length `in_ports_array`; `struct gmidi_in_port` tracks per-cable transmit state.
- Descriptor construction: `f_midi_bind()` builds the AudioControl and MIDIStreaming descriptor set dynamically from `in_ports`/`out_ports`, including jack descriptors and endpoint associations. FS/HS/SS descriptor copies are produced from shared templates.
- Data path in: host OUT traffic is parsed in 4-byte USB MIDI event packets (`f_midi_handle_out_data()`), mapped by cable, and forwarded with `snd_rawmidi_receive()`.
- Data path out: ALSA output bytes are converted to USB MIDI packets by the state machine in `f_midi_transmit_byte()`. `f_midi_transmit()` drains active rawmidi ports into preallocated IN requests from `in_req_fifo`, serialized by `transmit_lock` and scheduled via `work_struct`.
- Integration role: `f_midi_set_alt()` enables endpoints and allocates/queues request pools; `f_midi_disable()` tears endpoints down; configfs attributes expose card index, buffer sizes, queue depth, port counts, ID, and interface string.
- Dependencies visible here: ALSA core/rawmidi APIs, composite USB gadget APIs, USB Audio/MIDI descriptor definitions, and `u_midi.h` for option structures.
- Risks and study notes: descriptor templates are global statics mutated during bind, so instance interactions depend on the gadget framework’s sequencing. Request ownership is split between endpoint completions and the kfifo pool; that lifecycle is worth tracing carefully. The MIDI byte-to-packet state machine is the main logic worth studying first.
