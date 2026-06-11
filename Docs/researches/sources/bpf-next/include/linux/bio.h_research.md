# Research: sources/bpf-next/include/linux/bio.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bio.h`
- Purpose: central block-I/O vector API for `struct bio` creation, iteration, splitting, chaining, completion, and buffer/page association.
- Important symbols: iterator macros (`bio_for_each_segment`, `bio_for_each_bvec`, `bio_for_each_segment_all`, folio iterators), state helpers (`bio_has_data`, `bio_data_dir`, `bio_advance`, `bio_segments`), allocation/lifecycle (`bio_alloc*`, `bio_init*`, `bio_put`, `bio_reset`, `bio_reuse`), page/folio addition, submission/completion (`submit_bio`, `bio_endio`), list utilities (`struct bio_list`), bioset infrastructure, and blkcg hooks.
- Dependencies: mempool, block types, uio, page/folio helpers, request-queue limits, optional cgroup and zoned block support.
- Integration role: this is one of the core block-layer headers. Filesystems, block drivers, DM/MD/remappers, and integrity code all build on these abstractions.
- Risks: heavy semantic overloading by op type. Discard/secure erase/write zeroes intentionally do not advance iterators like data I/O. Reference counting and chaining are subtle (`BIO_REFFED`, `BIO_CHAIN`, `__bi_cnt`, `__bi_remaining`). Cloned bios and all-segment iteration have explicit caveats.
- Study notes: understand three layers: iterator semantics, memory ownership/lifetime, and stacking/remapping support. The inline helpers encode many invariants that higher-level code relies on.
