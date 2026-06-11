# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_defs.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_defs.h`
- Purpose: shared HGSMI framing definitions for buffer headers, tails, sequence flags, and channel table sizing.
- Important symbols: `HGSMI_BUFFER_HEADER_F_SEQ_*`, `struct hgsmi_buffer_header`, `struct hgsmi_buffer_tail`, `HGSMI_NUMBER_OF_CHANNELS`.
- Dependencies/configuration: used directly by `vbox_hgsmi.c` when allocating guest-heap command buffers and computing checksums.
- Integration role: binary wire format for all HGSMI messages.
- Risks: packed layout and checksum input fields are ABI-critical; offset-sensitive hashing means even small structure changes would break host parsing.
- Study notes: this subset only uses single-buffer commands, but the header format supports multi-buffer sequences.
