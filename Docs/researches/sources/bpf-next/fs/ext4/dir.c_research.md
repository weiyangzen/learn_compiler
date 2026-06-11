# Research: sources/bpf-next/fs/ext4/dir.c

Source group: `group-003567-95a956d15d07`
Grouped report: `Docs/researches/groups/group-003567-95a956d15d07_research.md`

## `sources/bpf-next/fs/ext4/dir.c`
- Purpose and integration: ext4 directory iteration, validation, llseek semantics, htree directory traversal state, encrypted-name emission, and directory file operations.
- Important symbols/config: `ext4_readdir()` handles plain directories, inline-data directories, checksum verification, mapped block lookup, and encrypted name translation; `is_dx_dir()`, `ext4_dx_readdir()`, `hash2pos()/pos2maj_hash()/pos2min_hash()`, and the `struct fname` / `dir_private_info` tree manage htree iteration; `__ext4_check_dir_entry()` and `ext4_check_all_de()` validate directory entries; `ext4_dir_operations` exports the VFS file ops.
- Risks and study notes: there are multiple directory formats in play at once: linear, htree-indexed, inline-data, encrypted, and metadata-checksummed. Readdir correctness depends on `i_version` tracking and careful recovery when offsets point into stale data, so this file is a major interoperability and corruption-handling surface.
