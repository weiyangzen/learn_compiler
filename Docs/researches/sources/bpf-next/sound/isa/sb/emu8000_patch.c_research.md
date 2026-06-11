# Research: sources/bpf-next/sound/isa/sb/emu8000_patch.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/sb/emu8000_patch.c`
- Purpose: soundfont sample upload/free/reset support for EMU8000 DRAM.
- Important symbols: `snd_emu8000_sample_new()`, `snd_emu8000_sample_free()`, `snd_emu8000_sample_reset()`, DMA-open/close helpers, sample format conversion in `read_word()`, and module param `emu8000_reset_addr`.
- Dependencies: EMUX sample allocator (`snd_util_mem_alloc/free`), EMU8000 DMA helpers, user-copy/access APIs.
- Integration role: callback layer used by the generic EMUX soundfont engine to materialize samples into on-card DRAM, including loop transformation for bidirectional/reverse loops and optional blank-loop padding.
- Risks: uploads can be slow and interruptible; the code intentionally reschedules in the copy loop. The optional `emu8000_reset_addr` workaround exists because autoincrement writes are unreliable on some hardware, implying hardware fragility. Address/loop fields are mutated in-place after upload.
- Study notes: the DRAM address space is word-based, while soundfont metadata and allocator offsets are byte-based; most of the bookkeeping is conversion and loop-shape repair.
