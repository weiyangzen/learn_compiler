# Research: sources/bpf-next/drivers/usb/gadget/function/u_midi2.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_midi2.h`
- Purpose: configuration data model for MIDI 2.0 / UMP gadget functions.
- Key symbols: `struct f_midi2_block_info` models Function Block capabilities; `struct f_midi2_ep_info` models endpoint-level protocol/product metadata; `struct f_midi2_card_info` carries card-wide transport settings; `struct f_midi2_block_opts`, `f_midi2_ep_opts`, and `f_midi2_opts` organize configfs hierarchy and ownership.
- Configuration constants: `MAX_UMP_EPS` and `MAX_CABLES`; block arrays are capped by `SNDRV_UMP_MAX_BLOCKS` from ALSA.
- Dependencies: USB composite and ALSA UMP definitions from `sound/asound.h`.
- Integration role: supports configfs-style assembly of MIDI 2.0 endpoints and blocks with per-block naming, group ranges, protocol capability, and manufacturer/product identifiers.
- Risks: many fields are plain unsigned ints with comment-defined ranges only; validation must happen in users elsewhere. Pointer arrays (`blks[]`, `eps[]`) imply manual topology management.
- Study notes: the design is notably more hierarchical than legacy MIDI, reflecting UMP endpoint/block structure.
