## `sources/bpf-next/fs/udf/misc.c`
- **Purpose:** Low-level UDF descriptor helpers: extended attribute insertion/lookup, tagged block reads, and tag/CRC/checksum generation.
- **Key symbols:** `udf_add_extendedattr()` grows the inode-resident EA area and updates `extendedAttrHeaderDesc`; `udf_get_extendedattr()` walks EA records safely using `attrLength`; `udf_read_tagged()` validates `tagLocation`, `tagChecksum`, `descVersion`, and descriptor CRC; `udf_update_tag()`, `udf_new_tag()`, `udf_tag_checksum()` centralize on-disk tag maintenance.
- **Dependencies / integration:** Operates on `struct udf_inode_info` (`i_data`, `i_lenEAttr`, `i_lenAlloc`) and UDF superblock state (`s_udfrev`, serial number). Used by higher-level mount / inode / directory code whenever tagged descriptors or EAs are read or rewritten.
- **Risks / study notes:** `udf_add_extendedattr()` has a visible `TODO` for free EA space accounting and only accepts insertion when `loc & 0x01`; EA header validation is minimal before memmoves. `udf_get_extendedattr()` has good bounds checks and is a useful reference for safe on-disk iterator logic.

## `sources/bpf-next/fs/udf/namei.c`
- **Purpose:** UDF directory and namespace operations: lookup, create, link, unlink, mkdir/rmdir, rename, symlink creation, and exportfs file-handle support.
- **Key symbols:** `udf_fiiter_find_entry()` searches with `udf_fileident_iter`; `udf_fiiter_add_entry()` allocates or reuses `fileIdentDesc` slots and expands inline directories via `udf_expand_dir_adinicb()`; `udf_add_nondir()` wires a new inode into a directory entry; `udf_rename()` handles replacement, cross-directory moves, and `..` repair for moved directories; `udf_export_ops` implements NFS-style fh encode/decode.
- **Dependencies / integration:** Built around iterator helpers from `directory.c`, inode creation from `udf_new_inode()`, extent/block mapping helpers, filename conversion in `unicode.c`, and LVID unique IDs from `super.c`. It is the VFS-facing inode-operations layer for UDF directories.
- **Risks / study notes:** Many integrity checks defend against corrupted `icb.extLocation` values before unlink/rmdir/rename. Symlink encoding is limited to one block. `udf_encode_fh()` stores `parent_generation = inode->i_generation`, not the parent inode’s generation; that is worth verifying against expected exportfs semantics.

## `sources/bpf-next/fs/udf/osta_udf.h`
- **Purpose:** UDF on-disk specification constants and packed structure layouts derived from OSTA UDF 2.60.
- **Key symbols:** Identifier strings such as `UDF_ID_COMPLIANT`, `UDF_ID_VIRTUAL`, `UDF_ID_METADATA`; suffix structs (`domainIdentSuffix`, `UDFIdentSuffix`); metadata/VAT/sparing partition maps; `logicalVolIntegrityDescImpUse`; `allocDescImpUse`; OS class/ID constants.
- **Dependencies / integration:** Included transitively through `udfdecl.h`; almost every UDF parser in this subset uses these layouts to interpret descriptor payloads and partition map contents.
- **Risks / study notes:** All structs are `__packed`, so field access must stay endian-aware and size-sensitive. This file is the spec map for mount-time parsers in `super.c` and address translation in `partition.c`.

## `sources/bpf-next/fs/udf/partition.c`
- **Purpose:** Logical-to-physical block translation for plain, virtual, sparable, and metadata UDF partitions, plus sparing-table relocation updates.
- **Key symbols:** `udf_get_pblock()` dispatches through `udf_part_map::s_partition_func`; `udf_get_pblock_virt15()/virt20()` dereference VAT entries; `udf_get_pblock_spar15()` consults `sparingTable`; `udf_relocate_blocks()` edits sparing maps under `s_alloc_mutex`; `udf_get_pblock_meta25()` reads metadata or mirror metadata extents via `udf_try_read_meta()`.
- **Dependencies / integration:** Consumes partition-map state populated in `super.c`, VAT inode state, metadata inodes, and extent walkers like `inode_bmap()`. Every descriptor or file-data read that starts from logical UDF block addresses eventually depends on these translators.
- **Risks / study notes:** Translation returns `0xFFFFFFFF` as the generic invalid physical block sentinel. Virtual-map recursion is explicitly detected. Metadata reads fall back from metadata to mirror only if the main metadata file is present but lookup fails.

## `sources/bpf-next/fs/udf/super.c`
- **Purpose:** UDF filesystem mount, remount, teardown, descriptor-sequence discovery, partition-map loading, LVID handling, mount option parsing, and `statfs`.
- **Key symbols:** `udf_fill_super()` is the main mount pipeline; `udf_parse_param()` handles mount options such as `bs`, `novrs`, `adinicb`, `uid/gid`, `iocharset`; `udf_check_vsd()`, `udf_scan_anchors()`, `udf_process_sequence()` discover the volume; `udf_load_logicalvol()`, `udf_load_partdesc()`, `udf_load_vat()`, `udf_load_metadata_files()` populate runtime structures; `udf_open_lvid()/udf_close_lvid()` manage integrity state and dirty tracking.
- **Dependencies / integration:** Central consumer of almost all UDF helpers: tagged reads from `misc.c`, partition translation from `partition.c`, timestamp conversion from `udftime.c`, filename conversion for volume IDs from `unicode.c`, inode ops from other modules, and structure definitions from `osta_udf.h` / `ecma_167.h`.
- **Risks / study notes:** Read-write mounting is aggressively refused when descriptors imply unsupported semantics (`RW_INCOMPAT`, virtual partitions, invalid domain identifiers, missing/damaged LVID). Descriptor traversal has explicit nesting caps (`UDF_MAX_TD_NESTING`, `UDF_MAX_LVID_NESTING`) to resist corrupted media loops. This file is the best entry point for understanding the whole UDF runtime model.

## `sources/bpf-next/fs/udf/symlink.c`
- **Purpose:** Decode UDF path-component encoded symlink payloads into POSIX path strings and expose them through the pagecache/VFS.
- **Key symbols:** `udf_pc_to_char()` translates `pathComponent` sequences into `/`, `../`, `./`, or converted filename segments; `udf_symlink_filler()` reads the on-disk payload from inline data or block 0 and fills a folio; `udf_symlink_getattr()` overrides `st_size` to the decoded string length.
- **Dependencies / integration:** Uses `udf_get_filename()` for component decoding and attaches through `udf_symlink_aops` / `udf_symlink_inode_operations`. Creation-side encoding happens in `namei.c`.
- **Risks / study notes:** Only one-block symlinks are supported. Component parsing rejects overrun and oversize output, but silently ignores “component type 1 with empty ident” as rootish handling per current logic.

## `sources/bpf-next/fs/udf/truncate.c`
- **Purpose:** Extent truncation and preallocation discard for UDF files, including indirect allocation extent cleanup.
- **Key symbols:** `extent_trunc()` rewrites a single extent and frees dropped blocks as needed; `udf_truncate_tail_extent()` trims only the final extent to match `i_size`; `udf_discard_prealloc()` removes trailing preallocated `EXT_NOT_RECORDED_ALLOCATED` extents; `udf_truncate_extents()` is the full shrink path that walks extent descriptors and frees post-EOF storage.
- **Dependencies / integration:** Relies on extent iterators and writers from inode/balloc code (`udf_next_aext`, `udf_write_aext`, `udf_delete_aext`, `udf_free_blocks`) plus allocation-descriptor layout decisions from `udf_inode_info`.
- **Risks / study notes:** The code assumes shrinking only; growth must go elsewhere. There are explicit warnings for corrupted cases like extents extending well past EOF. Allocation extent descriptors are retagged with `udf_update_tag()` when indirect extent blocks shrink.

## `sources/bpf-next/fs/udf/udf_i.h`
- **Purpose:** Core in-memory UDF inode structures and extent-cache metadata.
- **Key symbols:** `struct extent_position` identifies a current extent descriptor location; `struct udf_ext_cache` caches a logical start plus extent position; `struct udf_inode_info` carries on-disk location, EA/allocation lengths, extent length, allocation format flags, inline data pointer, stream info, metadata buffer list, extent cache, and the embedded VFS inode.
- **Dependencies / integration:** Used across every UDF source file. `UDF_I()` is the standard cast from `struct inode *` to UDF-private state.
- **Risks / study notes:** Comments define the locking contract: `i_data_sem` and inode mutex serialize extent and allocation changes, with directories using inode mutex alone. Understanding these fields is necessary before reading `namei.c`, `truncate.c`, or inode/block-mapping code outside this subset.

## `sources/bpf-next/fs/udf/udf_sb.h`
- **Purpose:** UDF superblock-private runtime structures, feature flags, partition-map types, and helper accessors.
- **Key symbols:** Flag bits like `UDF_FLAG_USE_AD_IN_ICB`, `UDF_FLAG_STRICT`, `UDF_FLAG_RW_INCOMPAT`; partition type constants such as `UDF_VIRTUAL_MAP20` and `UDF_METADATA_MAP25`; per-map payload structs (`udf_meta_data`, `udf_sparing_data`, `udf_virtual_data`, `udf_bitmap`); `struct udf_sb_info` holds mount options, partition maps, LVID buffer, session/anchor/last-block state, NLS map, VAT inode, and allocation mutex.
- **Dependencies / integration:** This is the central shared state API for `super.c`, `partition.c`, directory operations, and allocation logic.
- **Risks / study notes:** Flag meaning matters for mount-mode transitions and feature gating. `s_lvid_dirty` is protected by `s_alloc_mutex`; credentials are separately protected by `s_cred_lock`.

## `sources/bpf-next/fs/udf/udfdecl.h`
- **Purpose:** UDF internal umbrella header: common includes, logging macros, constants, inline helpers, iterator structs, and cross-file function declarations.
- **Key symbols:** Logging wrappers `udf_err`, `udf_warn`, `udf_debug`; filename limits and padding; `udf_file_entry_alloc_offset()` / `udf_ext0_offset()`; `struct udf_fileident_iter`; `struct udf_vds_record`; `udf_updated_lvid()` sets LVID dirty state with assertions about open integrity mode.
- **Dependencies / integration:** Pulled into every UDF `.c` file here; it is the practical module interface layer.
- **Risks / study notes:** Helpful as a reading index: it shows which helpers live in which source file and how directory iteration / extent operations are supposed to be called.

## `sources/bpf-next/fs/udf/udfend.h`
- **Purpose:** Little-endian conversion helpers for UDF on-disk address and extent structs.
- **Key symbols:** `lelb_to_cpu()` / `cpu_to_lelb()` for logical block addresses; `lesa_to_cpu()` / `cpu_to_lesa()` for short allocation descriptors; `lela_to_cpu()` / `cpu_to_lela()` for long descriptors; `leea_to_cpu()` for extent descriptors.
- **Dependencies / integration:** Used throughout mount, directory, and partition code whenever raw `ecma_167` structs cross the CPU/on-disk boundary.
- **Risks / study notes:** Small but fundamental. It reduces repetitive endian handling and is worth checking first when tracing block-address interpretation bugs.

## `sources/bpf-next/fs/udf/udftime.c`
- **Purpose:** Convert between UDF on-disk timestamps and Linux `timespec64`.
- **Key symbols:** `udf_disk_stamp_to_time()` decodes `typeAndTimezone`, applies timezone offset, and sanitizes bogus subsecond fields; `udf_time_to_disk_stamp()` encodes local timezone via `sys_tz` and splits nanoseconds into centiseconds / hundreds of microseconds / microseconds.
- **Dependencies / integration:** Used by `super.c` for volume-recording times and likely by inode code elsewhere for file timestamps.
- **Risks / study notes:** Leap seconds are explicitly ignored. Timezone handling follows the UDF field rather than assuming UTC, which matters when validating mounted-media timestamps.

## `sources/bpf-next/fs/udf/unicode.c`
- **Purpose:** Convert between OSTA Compressed Unicode (CS0) and Linux-visible filenames / strings, including mangling for invalid or unrepresentable names.
- **Key symbols:** `get_utf16_char()` decodes 8-bit/16-bit CS0 and surrogate pairs; `udf_name_from_CS0()` converts to output charset or UTF-8 and optionally appends `#CRC` when translation is lossy or truncated; `udf_name_to_CS0()` encodes UTF-8/NLS input back to CS0; `udf_dstrCS0toChar()`, `udf_get_filename()`, `udf_put_filename()` are the public entry points.
- **Dependencies / integration:** Uses the superblock NLS mapping and CRC-ITU-T. Directory code (`namei.c`, `symlink.c`, mount-time volume ID parsing) depends on it for visible names.
- **Risks / study notes:** Slash translation and CRC-based mangling are Linux-facing policy, not just decoding. Invalid or oversized names are normalized rather than always rejected, so round-trip fidelity is not guaranteed.

## `sources/bpf-next/fs/ufs/Kconfig`
- **Purpose:** Kernel configuration surface for the UFS filesystem.
- **Key symbols/config:** `CONFIG_UFS_FS` enables read-only UFS support and selects `BUFFER_HEAD`; `CONFIG_UFS_FS_WRITE` gates experimental write support; `CONFIG_UFS_DEBUG` enables verbose debugging.
- **Dependencies / integration:** Drives whether `fs/ufs/Makefile` builds the module and whether `DEBUG`-guarded logging is compiled in.
- **Risks / study notes:** Help text makes write support explicitly dangerous/experimental. This is the top-level feature gate for the UFS half of the manifest.

## `sources/bpf-next/fs/ufs/Makefile`
- **Purpose:** Build recipe for the Linux UFS filesystem objects.
- **Key symbols/config:** Aggregates `balloc.o cylinder.o dir.o file.o ialloc.o inode.o namei.o super.o util.o` into `ufs.o`; adds `-DDEBUG` when `CONFIG_UFS_DEBUG=y`.
- **Dependencies / integration:** Directly tied to the `Kconfig` options above.
- **Risks / study notes:** The object list shows the module decomposition; this subset includes several but not all linked sources, so unresolved helpers are expected when reading any one file in isolation.

## `sources/bpf-next/fs/ufs/balloc.c`
- **Purpose:** Fragment/block allocation, free-space accounting, fragment growth, relocation of pagecache block numbers after reallocation, and cylinder-group bitmap scanning.
- **Key symbols:** `ufs_free_fragments()` / `ufs_free_blocks()` release storage and update cylinder-group/global counts; `ufs_new_fragments()` handles tail growth, fragment extension, or full-block move-and-copy; `ufs_add_fragments()`, `ufs_alloc_fragments()`, `ufs_alloccg_block()`, `ufs_bitmap_search()` implement the allocator; `ufs_change_blocknr()` retargets mapped buffers after block relocation.
- **Dependencies / integration:** Uses cylinder-group cache from `cylinder.c`, superblock private geometry/state, inode fragment metadata (`i_lastfrag`), and buffer-head based pagecache helpers. This is the core write-path storage allocator for UFS.
- **Risks / study notes:** Heavy mutable shared-state updates are serialized by `UFS_SB(sb)->s_lock`. Many integrity checks log/panic on bitmap inconsistencies. The allocator supports fragment granularity, which is the main conceptual difference from simpler block-only filesystems.

## `sources/bpf-next/fs/ufs/cylinder.c`
- **Purpose:** Read, cache, and LRU-manage UFS cylinder group metadata blocks.
- **Key symbols:** `ufs_read_cylinder()` populates a `ufs_cg_private_info` plus its backing buffer-head array; `ufs_put_cylinder()` flushes rotor fields back and drops cached buffers; `ufs_load_cylinder()` implements cache lookup / promotion / replacement.
- **Dependencies / integration:** Called by block and inode allocators (`balloc.c`, `ialloc.c`) whenever per-cylinder-group bitmaps or counters are needed.
- **Risks / study notes:** Cache policy changes depending on whether total cylinder groups exceed `UFS_MAX_GROUP_LOADED`. Errors here propagate widely because almost every allocator path depends on a valid `ufs_cg_private_info`.

## `sources/bpf-next/fs/ufs/dir.c`
- **Purpose:** UFS directory entry lookup, iteration, insertion, deletion, empty-directory checks, and directory file operations.
- **Key symbols:** `ufs_find_entry()` scans folios for a matching `ufs_dir_entry`; `ufs_add_link()` creates or splits directory records; `ufs_delete_entry()` merges the removed record into the previous slot; `ufs_make_empty()` writes `.` and `..`; `ufs_readdir()` uses `dir_emit()` with iversion-based revalidation; `ufs_check_folio()` validates on-disk directory structure.
- **Dependencies / integration:** Uses `ufs_prepare_chunk()` and block-mapped pagecache from `inode.c`, UFS superblock geometry, and file-private iversion cookies for seekdir/readdir stability.
- **Risks / study notes:** Structural validation is thorough and reports exact corruption modes. Directory operations are chunk-size aware (`s_dirblksize`), and record-splitting/merging rules are central to write-side correctness.

## `sources/bpf-next/fs/ufs/file.c`
- **Purpose:** Minimal regular-file `file_operations` table for UFS.
- **Key symbols:** `ufs_file_operations` is mostly generic VFS helpers: `generic_file_read_iter`, `generic_file_write_iter`, `generic_file_mmap_prepare`, `simple_fsync`, splice helpers, and leasing.
- **Dependencies / integration:** Works with inode/address-space operations defined in `inode.c`.
- **Risks / study notes:** This file is intentionally thin; the real semantics live in mapping and block-allocation callbacks elsewhere.

## `sources/bpf-next/fs/ufs/ialloc.c`
- **Purpose:** UFS inode allocation and free logic, including UFS2 lazy inode-chunk initialization.
- **Key symbols:** `ufs_free_inode()` clears the inode bitmap and updates counters; `ufs2_init_inodes_chunk()` zeroes newly initialized inode blocks on UFS2; `ufs_new_inode()` chooses a cylinder group, allocates an inode bit, initializes VFS/UFS inode state, inserts it into the inode hash, and writes UFS2 birthtime fields.
- **Dependencies / integration:** Uses cylinder-group loading from `cylinder.c`, on-disk count updates in superblock/cylinder metadata, and later relies on `inode.c` to persist full inode contents.
- **Risks / study notes:** Allocation policy is simplified compared with classic BSD descriptions: start in the parent’s CG, then quadratic rehash, then linear scan. It treats deleted directories as non-creatable parents and uses `insert_inode_locked()` before exposing the inode.

## `sources/bpf-next/fs/ufs/inode.c`
- **Purpose:** UFS inode read/writeback, block/fragment mapping, buffered I/O hooks, truncate logic, and inode eviction.
- **Key symbols:** `ufs_block_to_path()` maps a logical block to direct/single/double/triple-indirect offsets; `ufs_frag_map()` follows the pointer chain with sequence-lock retry logic; `ufs_inode_getfrag()` / `ufs_inode_getblock()` allocate direct or indirect fragments; `ufs_getfrag_block()` is the `get_block_t` callback used by pagecache I/O; `ufs_iget()` reads on-disk UFS1/UFS2 inodes; `ufs_update_inode()` writes them back; `ufs_truncate_blocks()` frees direct and indirect branches; `ufs_setattr()` routes size changes through `ufs_truncate()`.
- **Dependencies / integration:** Central bridge between VFS and the rest of UFS: it ties together allocators from `balloc.c`, directory write helpers from `dir.c`, and on-disk format accessors/macros from `ufs_fs.h` / `util.h`.
- **Risks / study notes:** Concurrency around metadata pointers uses `meta_lock` sequence locks plus `truncate_mutex`; this is the main area to study for race safety. The code supports both UFS1 and UFS2 layouts, inline symlinks, and fragment-based direct-block extension, making it the densest implementation file in the UFS subset.
