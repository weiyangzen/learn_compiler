# Research: sources/bpf-next/fs/fat/file.c

Source group: `group-003583-a578be380ba5`
Grouped report: `Docs/researches/groups/group-003583-a578be380ba5_research.md`

## `sources/bpf-next/fs/fat/file.c`
- Purpose: FAT regular-file VFS operations: ioctls, fsync, fallocate, truncate/freeing cluster chains, attribute handling, and mode/time policy.
- Important symbols: `fat_generic_ioctl()` dispatches FAT-specific ioctls including FITRIM; `fat_file_operations` exposes `release`, `fsync`, and `fallocate`; `fat_fallocate()` supports only `FALLOC_FL_KEEP_SIZE` or expanding allocation; `fat_free()` and `fat_truncate_blocks()` shrink/free cluster chains; `fat_getattr()` and `fat_setattr()` implement FAT-specific stat/setattr semantics.
- Dependencies: uses cluster mapping/freeing via `fat_get_cluster()`, `fat_ent_*()`, `fat_free_clusters()`, metadata sync helpers `mmb_*`, time truncation via `fat_truncate_time()`, and permission checks from generic VFS/security helpers.
- Integration role: this is the file-oriented policy layer above `inode.c` block mapping and `fatent.c` chain mutation. It translates generic VFS requests into FAT-compatible behavior, especially around immutable/system attributes and timestamp granularity.
- Risks: `fat_free()` updates on-disk inode state before freeing clusters, so failures can leave partial progress; keep-size fallocate allocates clusters without zeroing, depending on later semantics; FAT mode semantics intentionally reject or silently ignore some UNIX chmod/chown patterns.
- Study notes: watch the distinction between `i_size`, `i_blocks`, and `mmu_private`. `mmu_private` tracks physically allocated logical size and is central to allocation/truncate correctness.
