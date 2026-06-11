# Research: sources/bpf-next/sound/pci/emu10k1/memory.c

Source group: `group-004246-b5c4c083fe7d`
Grouped report: `Docs/researches/groups/group-004246-b5c4c083fe7d_research.md`

## `sources/bpf-next/sound/pci/emu10k1/memory.c`

- Purpose: manages EMU10K1 PTB/page-table-backed memory for PCM DMA mapping and synth/sample storage.
- Important symbols:
  - PTB helpers: `set_ptb_entry`, `set_silent_ptb`, `map_memblk()`, `unmap_memblk()`, `snd_emu10k1_memblk_map()`.
  - PCM DMA path: `snd_emu10k1_alloc_pages()`, `snd_emu10k1_free_pages()`, `snd_emu10k1_alloc_pages_maybe_wider()`.
  - Synth path: `snd_emu10k1_synth_alloc/free`, `snd_emu10k1_synth_memset`, `snd_emu10k1_synth_copy_from_user`.
  - Internal allocators track `first_page`, `last_page`, `pages`, `mapped_page`, and LRU-like mapped order.
- Dependencies/configuration:
  - Depends on ALSA util memory headers (`snd_util_memhdr`/`memblk`), DMA helpers, `emu->page_addr_table/page_ptr_table`, and `emu->silent_page`.
  - `emu->address_mode`, `PAGE_SIZE`, and `emu->iommu_workaround` change PTB geometry and allocation sizing.
- Integration role:
  - Supplies the page-mapped backing store used by PCM playback in `emupcm.c` and synth/sample users elsewhere.
- Risks:
  - Mapping may evict older unlocked blocks; callers rely on `map_locked` to prevent active PCM regions from being reclaimed.
  - IOMMU workaround widens allocations and requires sync with free logic; comments explicitly warn about this coupling.
  - Partial-page synth copy/memset code is page-walk based and sensitive to offset calculations.
- Study notes: understand the distinction between ALSA DMA buffers and EMU PTB mappings; this file translates between them.
