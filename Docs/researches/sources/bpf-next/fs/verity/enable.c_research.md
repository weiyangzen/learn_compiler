# Research: sources/bpf-next/fs/verity/enable.c

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/enable.c`
Purpose: implements `FS_IOC_ENABLE_VERITY`, including Merkle tree construction, descriptor population, and filesystem callbacks that persist verity metadata.

- Important symbols: `struct block_buffer` tracks partially filled tree blocks; `build_merkle_tree()` streams file data through `__kernel_read()`, incrementally hashes blocks, and writes tree blocks through `->write_merkle_tree_block`; `enable_verity()` orchestrates descriptor creation, tree build, `fsverity_info` creation, insertion into the global cache, and final filesystem commit.
- Dependencies: `fsverity_init_merkle_tree_params()`, `fsverity_hash_block()`, `fsverity_create_info()`, `fsverity_set_info()`, and filesystem verity ops `begin_enable_verity`, `write_merkle_tree_block`, `end_enable_verity`.
- Integration role: this is the transition from ordinary file to verity file. It coordinates VFS permissions (`mnt_want_write_file()`, `deny_write_access()`) with filesystem-specific metadata storage.
- Risks: long-running tree builds occur without holding the inode lock, relying on `deny_write_access()` and filesystem serialization; rollback depends on `end_enable_verity(filp, NULL, ...)` semantics. Short reads, file-size races, or filesystem bugs are treated as corruption/logic failures.
- Study notes: the code intentionally inserts `fsverity_info` into the global hash before setting `S_VERITY`, counting on readers to gate on inode flags. That ordering is subtle and worth remembering.
