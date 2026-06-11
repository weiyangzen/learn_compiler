# Research: sources/bpf-next/sound/isa/gus/gus_mem.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_mem.c`
- On-card DRAM allocator for GF1 sample/storage memory.
- Maintains an ordered doubly linked list of `snd_gf1_mem_block` allocations, supports shared allocations via `share_id`, and searches 8-bit or 16-bit bank layouts with alignment constraints in `snd_gf1_mem_find()`.
- `snd_gf1_mem_init()` seeds reserved regions such as InterWave LFO space and the default voice sample; `snd_gf1_mem_done()` frees the allocation list.
- Integration role: shared by PCM upload, synth/sample loaders, and proc/debug tooling.
- Risks/study notes: returned shared allocation path increments refcount but returns `NULL`, so callers must understand that convention. Allocation search is simple first-fit across bank boundaries and depends on precomputed bank sizes being accurate.
