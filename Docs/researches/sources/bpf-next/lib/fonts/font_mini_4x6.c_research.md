# Research: sources/bpf-next/lib/fonts/font_mini_4x6.c

Source group: `group-003971-2054f96dba63`
Grouped report: `Docs/researches/groups/group-003971-2054f96dba63_research.md`

## `sources/bpf-next/lib/fonts/font_mini_4x6.c`
Purpose: defines a very small 4x6 “MINI4x6” bitmap font intended for constrained display use. The source also embeds its own regeneration workflow.

Important symbols/configuration: `FONTDATAMAX` is `1536`, matching `256 × 6`. `fontdata_mini_4x6` stores 6 bytes per glyph. `font_mini_4x6` advertises `.idx = MINI4x6_IDX`, `.name = "MINI4x6"`, `.width = 4`, `.height = 6`, `.charcount = 256`, `.pref = 3`. The header comments explain the encoding: each row byte duplicates the 4-bit glyph pattern into both nybbles, and bits run left-to-right from MSB to LSB. The embedded Perl stub regenerates byte values from annotated `[* ]` patterns.

Dependencies/integration role: depends on `font.h` plus the documented Perl one-liner for regeneration. This file is both font asset and source-of-truth template for the nibble-packed 4-pixel-wide encoding used by the descriptor.

Risks: many control/high-byte glyphs are placeholders (`0xee` repeated rows), so this font is not a full-quality extended character set. The duplicated-nybble encoding is compact but non-obvious; code consuming it must treat it as 4-pixel data even though each row occupies a full byte. Hand edits are especially error-prone unless regenerated through the embedded script.

Study notes: this is the most implementation-specific file in the group. Unlike the 8-bit-wide fonts, its comments define the binary format explicitly, which is useful for understanding how the renderer likely interprets narrow fonts and why the raw bytes look repetitive.
