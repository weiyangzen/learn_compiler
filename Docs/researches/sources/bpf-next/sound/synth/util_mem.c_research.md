# Research: sources/bpf-next/sound/synth/util_mem.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/synth/util_mem.c`
- Purpose: tiny generic allocator for soundcard-local memory, tracking allocated blocks by offset inside a fixed-size address space.
- Important symbols: `snd_util_memhdr_new()/free()` manage allocator lifetime; `snd_util_mem_alloc()/free()` are mutex-wrapped public APIs; `__snd_util_mem_alloc()`, `__snd_util_memblk_new()`, `__snd_util_mem_free()` are unlocked internals; `snd_util_mem_avail()` reports remaining capacity.
- Dependencies/config: relies on Linux list API, mutexes, and ALSA `snd_util_memhdr` / `snd_util_memblk` definitions from `<sound/util_mem.h>`.
- Integration role: backing allocator for subsystems like the soundfont loader that need device-memory offsets rather than pageable kernel memory.
- Risks: first-fit allocator with no compaction can fragment; `__snd_util_mem_alloc()` depends on block list staying sorted by offset because new blocks are inserted adjacent to `prev`; sizes are rounded to even bytes only.
- Study notes: `hdr->block_extra_size` lets callers extend block records, so users may cast beyond base `snd_util_memblk`.
