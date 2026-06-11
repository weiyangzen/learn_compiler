# Research: sources/bpf-next/fs/ntfs/compress.c

Source group: `group-003630-fc9d3f04c427`
Grouped report: `Docs/researches/groups/group-003630-fc9d3f04c427_research.md`

## `sources/bpf-next/fs/ntfs/compress.c`
- Purpose: NTFS compressed-attribute implementation, covering decompression for reads, compression for writes, compression-block I/O, and temporary compression-buffer management.
- Important symbols/configuration: compression constants (`NTFS_SB_SIZE`, `NTFS_SB_IS_COMPRESSED`, `NTFS_MAX_CB_SIZE`), global `ntfs_compression_buffer` protected by `ntfs_cb_lock`, buffer lifecycle (`allocate_compression_buffers()`, `free_compression_buffers()`), decompressor `ntfs_decompress()`, read path `ntfs_read_compressed_block()`, LZ-style match finder/compressor (`struct compress_context`, `ntfs_best_match()`, `ntfs_skip_position()`, `ntfs_compress_block()`), compressed block writer `ntfs_write_cb()`, and public write path `ntfs_compress_write()`.
- Dependencies: tight coupling with attribute/runlist code, cluster allocation/free, page cache, block-device page reads, and NTFS compressed-size/block-size metadata from `ntfs_inode`.
- Integration role: translates between NTFS compression-block layout on disk and normal page-cache contents for compressed unnamed data streams; write path rewrites whole compression blocks and updates runlists/mapping pairs.
- Risks: very high complexity. Read path manually coordinates page locking, runlist mapping, raw block reads, decompression, and page finalization. Write path may punch a whole block, reallocate clusters, recompress, and rewrite mapping pairs. Global decompression buffer serializes work and increases contention. Many failures log but continue with partial cleanup strategies.
- Study notes: start with the data model: NTFS compression works in 4 KiB sub-blocks inside larger compression blocks (`block_clusters`/`block_size`). Then read `ntfs_read_compressed_block()` for read-side flow and `ntfs_write_cb()` for write-side replacement semantics. The compressor is optimized around hash chains, lazy matching, and 16-bit phrase tokens.
