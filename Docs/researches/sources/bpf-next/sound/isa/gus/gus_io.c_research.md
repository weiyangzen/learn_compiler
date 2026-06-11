# Research: sources/bpf-next/sound/isa/gus/gus_io.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_io.c`
- Low-level GF1/InterWave register and DRAM I/O primitives, including address packing/unpacking for enhanced vs legacy modes.
- Exposes raw and locked variants of 8/16-bit register access, AdLib writes, DRAM byte access, and voice address encode/decode (`snd_gf1_write_addr/read_addr`).
- `snd_gf1_select_active_voices()` also derives playback frequency from active voice count, reflecting GF1 hardware’s voice-count/rate tradeoff.
- Integration role: foundational utility layer used by almost every GUS source file; exported later in `gus_main.c`.
- Risks/study notes: address bit layout is hardware-specific and easy to break; many helpers assume the caller selected the correct voice/page context. The explicit memory barriers and duplicated locked/unlocked APIs are central to correctness.
