# Research: sources/bpf-next/sound/soc/intel/avs/cldma.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/cldma.c`
Purpose: implementation of the code-loader DMA path used on CLDMA-capable AVS platforms for base firmware and module transfer. Important symbols are the global `code_loader`, runtime fields in `struct hda_cldma`, BDLE setup via `cldma_setup_bdle()`, buffer filling in `hda_cldma_fill()`, and the delayed work loop that waits for IOC completions. Dependencies include HDA stream register helpers, AVS DSP interrupt enable bits, DMA buffer allocation, and firmware loader code. Integration role: low-level transport used by `loader.c` for CLDMA-based platforms. Risks/study notes: transfer uses a single stream index/tag and shared global object, so concurrency is not designed for multiple simultaneous loads; stop/reset ordering and interrupt re-enable semantics are critical to avoid hung firmware loads.
