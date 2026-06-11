# Research: sources/bpf-next/drivers/md/dm-verity.h

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-verity.h`
- Purpose: central dm-verity internal header defining target state, per-io state, enums, and exported hashing/query helpers.
- Important symbols/configuration: `enum verity_mode`, `enum verity_block_type`; `struct dm_verity` with devices, crypto state, root digest/salt, tree geometry, mode bits, workqueue, optional FEC, validated-block bitset, signature descriptor, and IO/mempool resources; `struct dm_verity_io` stores per-bio verification state, pending blocks, temporary digests, and either SHA-256 or generic shash context.
- Performance-related fields: `use_bh_wq`, `use_sha256_lib`, `use_sha256_finup_2x`, and `pending_blocks[2]` expose the two main fast paths used by the target implementation.
- Dependencies: DM IO/bufio/device-mapper, crypto hash/SHA-256, IRQ context awareness.
- Integration role: shared contract among dm-verity target, FEC, signature verification, and loadpin integration. The exported declarations here are the safe cross-file API surface.
- Risks: `struct dm_verity_io` ends with a variable-sized `hash_ctx` interpretation, so constructor-side `per_io_data_size` calculations must remain exact.
- Study notes: this header is the best compact map of dm-verity runtime state before reading the large target source.
