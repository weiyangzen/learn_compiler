# Research: sources/bpf-next/include/linux/jbd2.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jbd2.h`
- Purpose: master public/internal header for JBD2 journaling, defining on-disk journal layout, in-memory transaction/journal state, feature bits, and the journaling API used by filesystems such as ext4.
- Important symbols/config:
  - On-disk ABI: `journal_header_t`, `commit_header`, `journal_block_tag_t`, `journal_block_tag3_t`, `journal_superblock_t`, block type constants, checksum feature flags.
  - Runtime core types: `handle_t`, `journal_t`, `transaction_t`, `struct jbd2_inode`, `struct jbd2_journal_handle`, `struct journal_s`.
  - Feature helpers: `jbd2_has_feature_*()`, `jbd2_set_feature_*()`, `jbd2_clear_feature_*()`.
  - State/locking: `enum jbd_state_bits`, `j_list_lock`, `j_state_lock`, buffer flag helpers, `jbd_lock_bh_journal_head()`.
- Dependencies: heavy kernel integration through buffer heads, block layer, CRC32C, timers, slab, wait queues, `journal-head.h`, VFS inodes, lockdep, procfs, and architecture-specific jump/IO/barrier helpers.
- Integration role: this is the contract between filesystems and JBD2 for transaction start/stop, metadata access, revoke handling, checkpointing, recovery, and fast commit callbacks.
- Risks:
  - On-disk structures are big-endian and feature-gated; misinterpreting feature bits or tag sizes is format-corrupting.
  - Locking is subtle and documented inline; violating lock order around `j_list_lock`, `b_state_lock`, and `j_state_lock` is a deadlock risk.
  - Several fields are intentionally racy or only valid under specific locks, so “readable struct” does not mean “safe to inspect anywhere.”
- Study notes: this header mixes stable disk-format definitions with non-opaque runtime internals; separate those mentally when reading. Fast commit support is layered in via dedicated fields/callbacks rather than a separate API family.
