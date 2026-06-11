# Research: sources/bpf-next/fs/btrfs/lzo.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/lzo.c`
- Purpose: implements Btrfs-specific LZO workspace management and the on-disk/in-bio LZO compression format for compressed extents.
- Important symbols: `lzo_alloc_workspace`, `lzo_free_workspace`, `lzo_compress_bio`, `lzo_decompress_bio`, `lzo_decompress`, helper routines for folio/bio packing, and exported compression-level descriptor `btrfs_lzo_compress`. The format uses a global header plus per-segment headers, each `LZO_LEN` bytes.
- Dependencies: kernel LZO library, folio/bio helpers, Btrfs compression helpers (`btrfs_alloc_compr_folio`, `btrfs_decompress_buf2page`, etc.), inode/fs metadata, and logging via `btrfs_err`.
- Integration role: converts between page-cache/file data and Btrfs compressed extent layout, including multi-segment regular extents and single-segment inline extents. It feeds/writebacks compressed bios and reconstructs data on read.
- Risks: format handling is boundary-sensitive: segment headers must not cross sector boundaries, zero padding is significant, and size validation protects against corrupt extents. Error paths must carefully free only unqueued folios. Compression aborts early with `-E2BIG` if output expansion exceeds acceptable bounds.
- Study notes: the large block comment at top is the authoritative visible format description; the rest of the file closely implements that format with folio-sized buffering.
