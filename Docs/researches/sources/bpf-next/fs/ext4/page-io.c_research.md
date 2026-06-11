# Research: sources/bpf-next/fs/ext4/page-io.c

Source group: `group-003574-ab1b04de7856`
Grouped report: `Docs/researches/groups/group-003574-ab1b04de7856_research.md`

## `sources/bpf-next/fs/ext4/page-io.c`
- Purpose: buffered writeback completion and BIO submission for ext4 page/folio I/O, especially unwritten extent conversion after writeback finishes.
- Key symbols: slab caches `io_end_cachep` / `io_end_vec_cachep`; `ext4_io_end_t` lifecycle helpers (`ext4_init_io_end`, `ext4_get_io_end`, `ext4_put_io_end`, `ext4_put_io_end_defer`); completion handlers `ext4_end_bio()`, `ext4_finish_bio()`, and deferred worker `ext4_end_io_rsv_work()`.
- Dependencies: folio/buffer-head writeback state, block-layer BIO submission, fscrypt bounce-page encryption, journaling reserved handles, and extent conversion helper `ext4_convert_unwritten_io_end_vec()`.
- Integration role: writeback code builds BIOs with `ext4_io_submit_*`; on completion, this file clears `BH_Async_Write`, propagates I/O errors to mappings, ends folio writeback, and if necessary queues per-inode deferred completion to convert unwritten extents or abort the journal on data-write errors.
- Risk points: unwritten extent conversion must only happen after successful data I/O, otherwise stale data exposure is possible; deferred completion is mandatory when journal handles or reserved conversions are involved; bounce-page allocation retry behavior differs depending on existing BIO state and sync mode.
- Study notes: `ext4_bio_write_folio()` is the main buffered write submission path. It premarks all buffers under writeback before submission, preserves `TOWRITE` when dirty buffers cannot yet be written, and encrypts full block ranges into bounce folios when fs-layer crypto is active.
