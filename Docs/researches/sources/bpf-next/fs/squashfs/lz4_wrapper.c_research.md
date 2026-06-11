# Research: sources/bpf-next/fs/squashfs/lz4_wrapper.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/lz4_wrapper.c`
- Purpose: LZ4 codec backend.
- Important symbols: `lz4_comp_opts()` validates the on-disk LZ4 legacy-format option block; `lz4_init()` allocates separate input/output vmalloc buffers; `lz4_uncompress()` stages BIO contents into `input`, calls `LZ4_decompress_safe`, then copies to actor pages.
- Dependencies: kernel LZ4 API, page actors, BIO segment iteration.
- Integration role: registered as `squashfs_lz4_comp_ops` when `CONFIG_SQUASHFS_LZ4=y`.
- Risks: full compressed input is copied into a temporary buffer first; only “legacy” LZ4 format is accepted.
- Study notes: `alloc_buffer = 0`, so direct page actors are expected to supply actual destination pages or tolerate holes without extra temp allocation.
