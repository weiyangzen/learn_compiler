# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-nala.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-nala.h`
- Purpose: inline static initializer data for Nala-family mode table, included directly into `pwc-ctrl.c`.
- Important symbols: per-resolution/per-fps `Nala_table_entry` initializer values with `alternate`, `compressed`, and 3-byte `mode`.
- Integration role: supplies the only Nala mode-selection data used by `set_video_mode_Nala()`.
- Risks: include-file style hides ownership and can be missed by tooling; compressed Nala modes exist here even though the decompressor path is not implemented later.
- Study notes: this file is data-only but ABI-relevant because the `mode` bytes are sent directly to hardware.
