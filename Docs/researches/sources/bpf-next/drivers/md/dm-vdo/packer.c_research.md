# Research: sources/bpf-next/drivers/md/dm-vdo/packer.c

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/packer.c`
- Purpose: collects compressed data fragments from `data_vio`s into packed compressed blocks, writes them as shared compressed blocks, and coordinates cancellation/flush/drain behavior.
- Important symbols/config:
  - Format/version: `COMPRESSED_BLOCK_1_0`, `COMPRESSED_BLOCK_1_0_SIZE`, `vdo_get_compressed_block_fragment`.
  - Bin management: `make_bin`, `insert_in_sorted_list`, `select_bin`, `add_to_bin`, `remove_from_bin`, `write_bin`.
  - Lifecycle: `vdo_make_packer`, `vdo_free_packer`, `vdo_attempt_packing`, `vdo_flush_packer`, `vdo_drain_packer`, `vdo_resume_packer`.
  - Write completion/error path: `compressed_write_end_io`, `finish_compressed_write`, `handle_compressed_write_error`, `release_compressed_write_waiter`.
- Dependencies/integration:
  - Tied to `data_vio` compression state machine, allocation metadata, I/O submission, admin state, and mapping-state encodings.
  - Uses packer-thread affinity and VDO completion system.
- Risks:
  - Correctness relies on tight coordination with `data_vio` compression stages and cancellation rendezvous.
  - Bins are mutated in place and re-sorted by free space; stale `compression.bin/slot` fields would corrupt batching.
  - Single-fragment “compressed block” is intentionally discarded to avoid pointless compressed writes.
- Study notes:
  - Best-fit binning is used; if nothing fits, the fullest bin may be flushed unless that would waste more than abandoning compression.
  - The first uncanceled entry in a bin becomes the “agent” whose scratch/compressed buffer is reused for the whole packed block.
