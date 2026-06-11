# Research: sources/bpf-next/drivers/video/fbdev/edid.h

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/edid.h`
Macro-only EDID/DDC parsing header: offsets into the 128-byte EDID block plus helpers for decoding detailed timing descriptors and DPMS flags. The important symbols are the `*_START`/`*_SIZE` constants and macros like `PIXEL_CLOCK`, `H_ACTIVE`, `V_SYNC_OFFSET`, and `INTERLACED`. Integration role is shared parsing support for fbdev drivers; study note is that many macros implicitly require a local `block` pointer and are unsafe around side effects.
