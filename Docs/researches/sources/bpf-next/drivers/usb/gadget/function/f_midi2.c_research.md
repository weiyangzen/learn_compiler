# Research: sources/bpf-next/drivers/usb/gadget/function/f_midi2.c

Source group: `group-003416-2bd1f76225cb`
Grouped report: `Docs/researches/groups/group-003416-2bd1f76225cb_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_midi2.c`
- Purpose: USB MIDI 2.0 gadget function with dual-mode operation: MIDI 1.0 compatibility on altsetting 0 and MIDI 2.0/UMP transport on altsetting 1.
- Core state: `struct f_midi2` owns the USB function, ALSA UMP card, mode state, MIDI1 cable mappings, per-endpoint UMP state, request-pool lock, and dynamic USB strings. `struct f_midi2_ep` models each UMP endpoint plus its function blocks; `struct f_midi2_usb_ep` manages each USB endpoint’s request pool via a bitmap.
- UMP handling: `process_ump()` routes received UMP words into ALSA and optionally intercepts stream messages. `process_ump_stream_msg()` implements endpoint/block discovery, protocol switching, and string/info replies over EP-in.
- MIDI1 compatibility: altset 0 reuses a MIDI-byte state machine (`process_midi1_byte()`) to translate between legacy USB MIDI packets and UMP streams, using cable-to-group mappings built from configfs block definitions.
- Descriptor generation: bind-time code dynamically assembles FS/HS/SS descriptor lists, including AudioControl, MIDI 1.0 compatibility descriptors, MIDI 2.0 endpoint descriptors, and Group Terminal Block descriptors served through `f_midi2_setup()`.
- Configfs model: card options live at the function root; child groups `ep.N` define UMP endpoints; nested `block.N` groups define function blocks. `verify_parameters()` checks protocol/group consistency before allocation.
- Integration role: `f_midi2_set_alt()` switches between MIDI1 and MIDI2 endpoint sets, allocating/freeing requests per mode; ALSA UMP endpoints are created in `f_midi2_create_card()` and triggered back into USB transmit paths.
- Dependencies visible here: ALSA UMP/core/control APIs, USB Audio/MIDI v2 descriptor definitions, composite gadget APIs, and `u_midi2.h` for configfs-side type definitions.
- Risks and study notes: this file mutates shared static descriptor templates, guarded by `f_midi2_desc_mutex`; that lock is essential. Request-pool correctness, mode switches while I/O is active, and cable/group mapping validity are the main complexity points. For study, start with `verify_parameters()`, `fill_midi1_cable_mapping()`, `f_midi2_bind()`, then the UMP stream message handlers.
