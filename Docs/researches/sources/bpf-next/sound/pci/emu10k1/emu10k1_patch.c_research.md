# Research: sources/bpf-next/sound/pci/emu10k1/emu10k1_patch.c

Source group: `group-004244-f8a4a3cfe356`
Grouped report: `Docs/researches/groups/group-004244-f8a4a3cfe356_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emu10k1_patch.c`
- Sample transfer/allocation backend for the EMU10K1 wavetable synth. It allocates sample RAM blocks, adds required blank head/loop padding, optionally unrolls loops to satisfy cache behavior, copies user sample data with format-dependent conversions, and frees blocks.
- Important symbols: `snd_emu10k1_sample_new()`, `snd_emu10k1_sample_free()`, constants `BLANK_LOOP_*`, `BLANK_HEAD_SIZE`.
- Dependencies: synth memory helpers (`snd_emu10k1_synth_alloc/free/memset/copy_from_user`), SoundFont sample metadata, and EMU synth memory header.
- Integration role: used by the synth operator table in `emu10k1_callback.c` to materialize SoundFont samples in card memory.
- Risks: format handling is subtle: 8-bit vs 16-bit changes shifts/fill/xor behavior, and unsupported bidirectional/reverse loops are only warned about. Loop unrolling mutates `sp->v.*` offsets in-place. User copy failure requires careful rollback.
- Study notes: the cache/loop commentary explains why the driver rewrites loop layout instead of doing a naïve copy.
