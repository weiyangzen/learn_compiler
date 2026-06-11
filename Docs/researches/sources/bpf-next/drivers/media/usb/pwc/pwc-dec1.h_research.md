# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-dec1.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec1.h`
- Purpose: header for codec1 decompression state.
- Important symbols: `struct pwc_dec1_private { int version; }`; `pwc_dec1_init()`.
- Integration role: embeds per-device codec1 state in `struct pwc_device`.
- Study notes: very small state footprint reflects missing decompressor body.
