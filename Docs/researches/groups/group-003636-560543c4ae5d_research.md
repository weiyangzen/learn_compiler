## `sources/bpf-next/fs/ntfs3/fsntfs.c`
- Purpose: core NTFS3 filesystem support layer for record fixups, system-file discovery (`$Extend`, `$Secure`, `$ObjId`, `$Reparse`), cluster/MFT allocation, raw run/block I/O, volume dirty-state management, security descriptor validation/storage, reparse/object-id indexing, Windows-name validation, and volume label updates.
- Important symbols/config: global NTFS metadata names (`NAME_MFT`, `NAME_EXTEND`, `I30_NAME`, `SII_NAME`, `SDH_NAME`, etc.) define well-known file/stream/index identifiers; `CONFIG_NTFS3_LZX_XPRESS` gates `WOF_NAME`; `NTFS_FLAGS_*`, `MFT_REC_*`, `SecurityDescriptorsBlockSize`, `NTFS_MIN_MFT_ZONE`, `ALLOCATE_*` drive behavior.
- Key implementation points: `ntfs_fix_pre_write()` / `ntfs_fix_post_read()` implement Update Sequence Array protection on multi-sector records; `ntfs_extend_init()` wires optional `$Extend` children into `sbi`; `ntfs_loadlog_and_replay()` loads `$MFT`, replays `$LogFile`, and optionally wipes initialized log space with `ntfs_bio_fill_1()`.
- Allocation/integration role: `ntfs_look_for_free_space()`, `ntfs_check_free_space()`, `ntfs_extend_mft()`, `ntfs_look_free_mft()`, `ntfs_mark_rec_free()`, `mark_as_free_ex()`, and `run_deallocate()` maintain both data-cluster and MFT-record bitmaps and the reserved MFT zone; these are foundational for create/unlink/attribute growth paths in `inode.c` and index growth in `index.c`.
- Raw I/O path: `ntfs_sb_write[_run]()`, `ntfs_bread[_run]()`, `ntfs_read_run_nb_ra()`, `ntfs_get_bh()`, `ntfs_write_bh()`, `ntfs_read_write_run()`, and `ntfs_vbo_to_lbo()` bridge runlists to buffer_heads/page cache; these routines are the common substrate for metadata writes, security stream access, and index buffer I/O.
- Security/reparse/object-id role: `ntfs_security_init()`, `ntfs_get_security_by_id()`, and `ntfs_insert_security()` parse `$Secure::{SII,SDH,SDS}` and deduplicate descriptors by `security_hash()`; `ntfs_reparse_init()`, `ntfs_objid_init()`, `ntfs_insert_reparse()`, `ntfs_remove_reparse()`, `ntfs_objid_remove()` attach index helpers for higher-level create/remove flows.
- Risks: many routines depend on lock ordering across `ni_lock`, bitmap rwsems, and run locks; several paths intentionally repair or tolerate damage (`-E_NTFS_FIXUP`, reserved-record scanning), so corrupt-media handling is subtle; `ntfs_insert_security()` performs multi-step SDS + index updates without an obvious local rollback for every partial failure.
- Study notes: this file is the best map of `ntfs_sb_info` responsibilities; follow `ntfs_set_state()` for dirty-bit semantics and `valid_windows_name()` for Windows-compatibility enforcement used during create/rename.

## `sources/bpf-next/fs/ntfs3/index.c`
- Purpose: generic NTFS B-tree/index engine used for directory indexes (`$I30`) and special indexes (`$SII`, `$SDH`, `$O`, `$Q`, `$R`), covering comparison, search, insert, delete, split/merge, bitmap management, and index-allocation buffer I/O.
- Important symbols/config: `s_index_names[INDEX_MUTEX_TOTAL]` maps index mutex class to stream name; comparison dispatch comes from `get_cmp_func()` using `INDEX_ROOT.type` and `rule`; `cmp_fnames()`, `cmp_uint()`, `cmp_sdh()`, and `cmp_uints()` define collation semantics for each index family.
- Core data structures: `struct ntfs_fnd` is the search path/cache used across find/insert/delete; `struct indx_node` represents an index allocation buffer in memory; `struct bmp_buf` abstracts resident/nonresident index bitmap access.
- Search/read path: `indx_init()` validates root geometry; `indx_get_root()` fetches the resident root; `indx_read_ra()` reads and fixup-validates allocation buffers through `ntfs_read_bh_ra()`; `indx_find()`, `indx_find_sort()`, and `indx_find_raw()` provide keyed lookup, sorted traversal, and raw enumeration.
- Mutation path: `indx_insert_entry()` chooses root vs buffer insertion; `indx_insert_into_root()` can convert a pure-root tree into root+allocation+bitmap form; `indx_insert_into_buffer()` splits full allocation buffers and promotes separator entries upward; `indx_delete_entry()` handles leaf deletion, replacement from descendants, subtree cleanup, and full collapse back to an empty resident root.
- Allocation/bitmap integration: `indx_create_allocate()`, `indx_add_allocate()`, `indx_find_free()`, `indx_mark_used()`, `indx_mark_free()`, `indx_used_bit()`, `indx_shrink()`, and `indx_free_children()` tie index B-tree shape to separate NTFS bitmap/allocation attributes and call back into cluster allocation via attribute helpers.
- Risks: correctness depends on delicate invariants between on-disk entry sizes/flags and in-memory search stacks; many error paths must restore partially modified roots/buffers/bitmaps; recursion in `indx_insert_into_buffer()` and `indx_find_buffer()` is shallow in practice but still complicates corruption handling.
- Study notes: pair this with `namei.c` and `fsntfs.c` to see actual users; `hdr_find_e()`, `hdr_insert_de()`, and `hdr_delete_de()` are the local primitives most higher-level behavior builds on.

## `sources/bpf-next/fs/ntfs3/inode.c`
- Purpose: inode instantiation and core file I/O integration for NTFS3, including MFT record parsing, `iget` plumbing, iomap-based read/write mapping, resident/nonresident writeback, symlink reparse handling, and inode creation/link/unlink helpers.
- Key read path: `ntfs_read_mft()` parses one MFT record into VFS inode state by enumerating attributes (`ATTR_STD`, `ATTR_LIST`, `ATTR_NAME`, `ATTR_DATA`, `ATTR_ROOT`, `ATTR_ALLOC`, `ATTR_BITMAP`, `ATTR_REPARSE`, `ATTR_EA_INFO`), loads runlists, sets timestamps/mode/flags, initializes directory or file operations, and validates sequence number/use bits against `MFT_REF`.
- Important dependencies: relies heavily on attribute/run helpers (`mi_read`, `ni_enum_attr_ex`, `run_unpack_ex`, `ntfs_load_attr_list`, `indx_init`, `ni_parse_reparse`, `ntfs_get_wsl_perm`), and on VFS+iomap APIs for file I/O (`iomap_read_folio`, `iomap_writepages`, `iomap_bmap`).
- I/O integration role: `ntfs_iomap_begin()` maps VBO to physical storage via `attr_data_get_block()`, distinguishing inline resident data, mapped extents, sparse holes, delalloc, and unwritten tails; `ntfs_iomap_end()`, `ntfs_iomap_put_folio()`, `ntfs_writeback_range()`, `ntfs_writepages()`, and `ntfs_read_folio()` enforce valid-data semantics (`ni->i_valid`) and handle compressed vs normal files.
- Creation/mutation path: `ntfs_create_inode()` is the high-level constructor for files, dirs, symlinks, devices, and atomic-open creates; it allocates an MFT record, builds standard/name/security/root/data/reparse attributes, inserts ACL/WSL metadata, and finally inserts the new directory entry via `indx_insert_entry()`. `ntfs_link_inode()` and `ntfs_unlink_inode()` wrap hard-link and removal logic around name/index updates.
- Reparse/symlink handling: `ntfs_create_reparse_buffer()`, `ntfs_readlink_hlp()`, `ntfs_translate_junction()`, and `ntfs_get_link()` implement Windows reparse-buffer encoding/decoding and Linux path translation for symlinks and junctions.
- Risks: `ntfs_read_mft()` mixes validation, parsing, and side effects, so partial corruption can be hard to localize; `ntfs_create_inode()` has a long rollback chain across MFT, EA, reparse index, and directory index updates; `inode_read_data()` advances destination by `PAGE_SIZE` rather than `op`, which is intentional only if callers always use page-sized chunks.
- Study notes: this is the main bridge between NTFS metadata and Linux VFS semantics; follow `ntfs_iget5()` for inode cache behavior and `ntfs_iomap_begin()` for how sparse/compressed/resident cases are surfaced to generic iomap code.

## `sources/bpf-next/fs/ntfs3/lib/decompress_common.c`
- Purpose: shared canonical-Huffman decode-table builder used by both XPRESS and LZX decompressors.
- Main symbol: `make_huffman_decode_table()` validates codeword lengths, detects oversubscribed/incomplete codes, sorts symbols canonically by length and value, fills direct-lookup entries, and builds overflow binary trees for long codewords.
- Important constraints: supports up to 2048 symbols, `table_bits <= 13`, `max_codeword_len <= 23`; output table layout packs short-code entries as `len<<11 | sym`, while tree/internal nodes use high bits `0xC000`.
- Dependencies/integration: exported to `xpress_decompress.c` and `lzx_decompress.c`; relies on temporary `working_space` passed by caller rather than allocating.
- Risks: callers must size `decode_table` and `working_space` exactly as documented; incomplete but fully empty codes are accepted deliberately for LZX/XPRESS compatibility.
- Study notes: understanding this function explains the encoding assumptions behind `read_huffsym()` in the header.

## `sources/bpf-next/fs/ntfs3/lib/decompress_common.h`
- Purpose: shared decompression support header for XPRESS/LZX, providing bitstream primitives, fast Huffman-symbol decode, and generic LZ77 match copying.
- Important symbols/config: `forceinline`, `FAST_UNALIGNED_ACCESS`, `WORDBYTES`, `struct input_bitstream`, `make_huffman_decode_table()`, `read_huffsym()`, and `lz_copy()`.
- Bitstream model: bits are consumed from little-endian 16-bit coding units but ordered high-to-low in `bitbuf`; helpers cleanly separate ensure/peek/remove/pop/read and allow literal-byte interleaving.
- Performance role: `lz_copy()` has architecture-gated fast paths for non-overlapping word copies and offset-1 run-length-style expansion; falls back to bytewise copying when necessary.
- Dependencies/integration: included by both decompressor implementations; depends only on kernel utility headers (`unaligned`, `slab`, `string`, types/compiler).
- Risks: fast paths intentionally overcopy up to a machine word, so callers must ensure output slack (`bufend`) exactly as documented; bitstream helpers return zero on truncated input, pushing some validation burden to callers.
- Study notes: this header is effectively the decompressor runtime; `read_huffsym()` plus `make_huffman_decode_table()` form the central decode contract.

## `sources/bpf-next/fs/ntfs3/lib/lib.h`
- Purpose: minimal public interface for NTFS3’s optional XPRESS and LZX decompressor modules.
- Exposed API: allocator/free/decompress triplets for `xpress_decompressor` and `lzx_decompressor`.
- Integration role: lets other NTFS3 code use decompression without depending on private struct layouts from the implementation files.
- Dependencies: only includes `linux/types.h`; all concrete types stay opaque.
- Risks/study notes: no versioning or feature flags here, so ABI is purely intra-kernel-source; the header is simple but indicates the decompression subsystem is designed for reusable stateful decoders rather than stateless one-shot helpers.

## `sources/bpf-next/fs/ntfs3/lib/lzx_decompress.c`
- Purpose: in-kernel LZX decompressor for “System Compressed” NTFS files, specialized to the 32 KiB window size used there.
- Important symbols/config: many format constants define block types, code sizes, table bits, offset-slot geometry, and E8 postprocessing behavior; `struct lzx_decompressor` stores all Huffman tables/lens plus shared working space.
- Core flow: `lzx_read_codeword_lens()` delta/RLE-decodes codeword lengths using the precode; `lzx_read_block_header()` parses block type/size and refreshes the relevant Huffman tables or recent-offset queue; `lzx_decompress_block()` decodes literals/matches and maintains recent offsets; `lzx_decompress()` loops blocks and optionally runs `lzx_postprocess()` for CALL-target undo.
- Dependencies: built directly atop `decompress_common.h` helpers (`input_bitstream`, `make_huffman_decode_table()`, `read_huffsym()`, `lz_copy()`).
- Integration role: provides the heavier decompressor behind NTFS system compression support; `lzx_allocate_decompressor()`/`lzx_free_decompressor()` make decoder state reusable across calls.
- Risks: many invalid-input cases return `-1` only after partial output mutation; the format has tricky block-header alignment and repeat-offset semantics, so bugs here would show as silent data corruption rather than mount-time failures.
- Study notes: the recent-offset queue and aligned-offset block logic are the format-specific parts worth focusing on after understanding the shared Huffman helpers.

## `sources/bpf-next/fs/ntfs3/lib/xpress_decompress.c`
- Purpose: in-kernel XPRESS Huffman decompressor for NTFS “System Compressed” files.
- Important symbols/config: fixed `XPRESS_NUM_SYMBOLS`, `XPRESS_MAX_CODEWORD_LEN`, `XPRESS_MIN_MATCH_LEN`, and `XPRESS_TABLEBITS`; `struct xpress_decompressor` contains one decode table, one lens array, and working space.
- Core flow: `xpress_decompress()` reads 4-bit packed codeword lengths from the front of the compressed buffer, builds the Huffman table, then decodes a stream of literals and matches; match symbols embed both `log2_offset` and base length, with extension bytes/u16s for long matches.
- Dependencies/integration: much simpler than LZX, but uses the same shared Huffman and LZ copy helpers; exported through `lib.h`.
- Risks: input truncation is handled by falling into the `invalid` path, but decode depends on bitstream helpers that zero-fill missing bits, so malformed input may not fail until later bounds checks.
- Study notes: this is the easier decompressor to read first; it is a compact example of how `make_huffman_decode_table()` and `read_huffsym()` are intended to be used.

## `sources/bpf-next/fs/ntfs3/lznt.c`
- Purpose: NTFS LZNT1 compressor/decompressor implementation for 4 KiB chunks, including both “standard” hashed matching and slower exhaustive matching.
- Important symbols/config: `LZNT_CHUNK_SIZE` is fixed at 0x1000; `struct lznt` holds match context and optional hash table; `s_max_len[]` and `s_max_off[]` encode the sliding format-dependent match encoding thresholds.
- Compression flow: `compress_chunk()` emits either literal bytes or packed `(offset,len)` pairs under 8-bit control bytes, falling back to uncompressed chunk storage when compression is not worthwhile; `compress_lznt()` iterates chunks and detects all-zero input as a special return value.
- Match search: `longest_match_std()` uses a two-entry rolling hash bucket for speed; `longest_match_best()` scans prior data exhaustively for better compression at much higher CPU cost; `get_lznt_ctx(level)` chooses mode.
- Decompression flow: `decompress_chunk()` interprets control bytes and backreferences; `decompress_lznt()` walks chunk headers, handles compressed/uncompressed chunks, pads partial final chunks with zeros, and returns produced length.
- Integration role: separate from XPRESS/LZX “system compression”; this is the native NTFS compression algorithm used for ordinary NTFS compressed file data.
- Risks: format handling is dense and bound-sensitive; `compress_chunk()` uses a `last` pointer to decide when compressed representation no longer fits, and off-by-one mistakes here would be serious; decompression tolerates zero-padding semantics that are NTFS-specific.
- Study notes: this file is self-contained and useful for understanding classic NTFS compression, especially the chunk header meanings (`0xB000` compressed vs `0x3FFF` uncompressed pattern).

## `sources/bpf-next/fs/ntfs3/namei.c`
- Purpose: directory/name operation layer for NTFS3, wiring VFS lookup/create/link/unlink/symlink/mkdir/rmdir/rename and case-insensitive dentry hashing/comparison to NTFS index/name machinery.
- Key symbol: `fill_name_de()` formats an NTFS directory entry (`NTFS_DE` + `ATTR_FILE_NAME`) from either preconverted Unicode or a VFS `qstr`; this is the common constructor used by create, link, unlink, and rename paths.
- VFS integration: `ntfs_lookup()` converts the pathname to UTF-16 and delegates to `dir_search_u()`; `ntfs_create()`, `ntfs_mknod()`, `ntfs_symlink()`, and `ntfs_mkdir()` funnel into `ntfs_create_inode()`; `ntfs_link()`, `ntfs_unlink()`, `ntfs_rmdir()`, and `ntfs_rename()` wrap locking, timestamp updates, and dirty marking around lower-level inode/index helpers.
- Parent/path handling: `ntfs3_get_parent()` resolves a parent from an `ATTR_NAME.home` reference for exportfs-like operations.
- Dentry semantics: `ntfs_d_hash()` and `ntfs_d_compare()` implement fast ASCII case-folding first, then fall back to UTF-16 conversion plus NTFS upcase-table comparison for non-ASCII names, matching Windows-style case-insensitive lookup.
- Dependencies: tightly coupled to `inode.c` and `index.c` through `ntfs_create_inode()`, `ntfs_link_inode()`, `ntfs_unlink_inode()`, `ni_rename()`, `dir_search_u()`, and UTF-16 conversion helpers.
- Risks: rename packs multiple temporary name entries into a single `PATH_MAX` allocation with layout assumptions enforced only by `static_assert`; lookup explicitly guards against null `i_op` from malformed non-base-record inodes, indicating real corruption exposure at this layer.
- Study notes: this is the clearest entry point for user-visible namespace operations; follow `fill_name_de()` into index insert/delete code to trace how Linux dentries become NTFS directory entries.
