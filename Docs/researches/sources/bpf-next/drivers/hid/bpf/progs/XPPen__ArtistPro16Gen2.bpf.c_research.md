# Research: sources/bpf-next/drivers/hid/bpf/progs/XPPen__ArtistPro16Gen2.bpf.c

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__ArtistPro16Gen2.bpf.c`
- Purpose: HID-BPF corrections for Artist Pro Gen2 14/16/19 devices. It fixes descriptor semantics, remaps a bogus eraser/tip combination, and compensates coordinate drift caused by pen tilt.
- Important symbols/configuration: product IDs `0x095A/0x095B/0x096A`, `fixed_rdesc[]`, `hid_fix_rdesc_xppen_artistpro16gen2`, `xppen_16_fix_eraser`, `compensate_coordinates_by_tilt`, `xppen_16_fix_angle_offset`, per-size offset tables `angle_offsets_{horizontal,vertical}_{14,16,19}`, and `probe`.
- Dependencies: same HID-BPF helper stack as the Artist24 program, plus heavy use of raw descriptor byte offsets and `hctx->hid->product` for per-model branching.
- Integration role: descriptor fixup changes the button layout to expose `Secondary Barrel Switch`, `Invert`, and `Eraser` correctly, then patches physical dimensions for 14-inch and 19-inch variants by editing descriptor bytes in place; device-event processing first adjusts X/Y coordinates from tilt, then converts `Tip Switch + Invert + InRange` into eraser-only state.
- Risks: tilt compensation is table-driven and fully hardcoded, so correctness depends on the empirical tables staying aligned with firmware coordinate scaling; descriptor edits use fixed offsets (`62/63`, `72/73`, `17`) and exact descriptor size `113`; the `-128` tilt case is explicitly skipped because absolute angle would exceed the 0..127 tables.
- Study notes: this file is more than a semantic remap; it is also a calibration layer. The compensation math is simple saturation arithmetic around a precomputed `sin(angle) * height` model, making it easier for the verifier than runtime trig.
