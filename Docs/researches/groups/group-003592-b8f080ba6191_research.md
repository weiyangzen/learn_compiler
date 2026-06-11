## `sources/bpf-next/fs/hfsplus/hfsplus_fs.h`
- Central internal HFS+ header: defines in-memory B-tree, bnode, superblock, inode, readdir/find state, mount flag bits, ioctl number, timestamp helpers, and the cross-file function prototypes that tie the filesystem together.
- Important symbols: `struct hfs_btree`, `struct hfs_bnode`, `struct hfsplus_sb_info`, `struct hfsplus_inode_info`; helpers/macros like `HFSPLUS_SB()`, `HFSPLUS_I()`, `HFSPLUS_IS_RSRC()`, `hfsplus_mark_inode_dirty()`, `hfsplus_min_io_size()`, and the compatibility aliases `hfs_* -> hfsplus_*`.
- Dependencies/integration: pulls in VFS/block/fs-context headers plus `hfsplus_raw.h`; every `.c` file here depends on its types, flag definitions, CNID-based routing, and exported prototypes.
- Risks/study notes: heavy lock/state coupling (`alloc_mutex`, `vh_mutex`, `tree_lock`, extent locks, spinlocks); several paths `BUG()` on unexpected CNIDs; inline offset/length guards in bnode access only log/correct rather than fail hard; timestamp conversion intentionally uses 32-bit wraparound semantics around `HFSPLUS_UTC_OFFSET`.

## `sources/bpf-next/fs/hfsplus/hfsplus_raw.h`
- Thin raw-format include wrapper for on-disk HFS+ definitions; this file itself defines no structs beyond include guards.
- Important role: centralizes inclusion of `linux/hfs_common.h`, which must provide raw HFS+/catalog/fork/unicode structure layouts referenced throughout the rest of the code.
- Dependencies/integration: included by both `hfsplus_fs.h` and implementation files such as `inode.c` and `unicode.c`; it is the boundary between in-memory driver state and on-disk wire layout.
- Risks/study notes: almost all ABI/on-disk assumptions are external to this snippet, so analysis of raw structure packing, endianness fields, and format constants depends on unavailable headers.

## `sources/bpf-next/fs/hfsplus/inode.c`
- Implements inode-facing data and metadata operations: address-space ops, open/release, setattr/getattr, fsync, inode creation/deletion, fork import/export, and catalog entry read/write.
- Important symbols: `hfsplus_aops`, `hfsplus_btree_aops`, `hfsplus_dentry_operations`, `hfsplus_new_inode()`, `hfsplus_cat_read_inode()`, `hfsplus_cat_write_inode()`, `hfsplus_file_fsync()`, `hfsplus_fileattr_get/set()`.
- Dependencies/integration: relies on extent mapping (`hfsplus_get_block`, `hfsplus_ext_write_extent`, `hfsplus_file_truncate`), catalog B-tree helpers, xattr listing, ioctl dispatch, and superblock commit helpers; this is the bridge from VFS inode/file methods to HFS+ catalog/extents/volume-header persistence.
- Risks/study notes: `hfsplus_file_fsync()` manually coordinates dirty bits across catalog/extents/attr/allocation files and superblock, so missed flag transitions can lose metadata; `hfsplus_release_folio()` frees cached bnodes based on folio index math and refcounts; resource-fork handling redirects open/release through `rsrc_inode`; permission decoding trusts on-disk `mode` enough to reject invalid file types with `-EIO`.

## `sources/bpf-next/fs/hfsplus/ioctl.c`
- Small ioctl layer exposing HFS+-specific boot “blessing” support.
- Important symbols: `HFSPLUS_IOC_BLESS`, `hfsplus_ioctl_bless()`, `hfsplus_ioctl()`. The bless path updates `finder_info[0]`, `[1]`, and `[5]` in both primary and backup volume headers.
- Dependencies/integration: uses VFS dentry/inode state, `dentry->d_fsdata` as the blessed CNID source, and `sbi->vh_mutex` to serialize volume-header mutation.
- Risks/study notes: write is privilege-gated with `CAP_SYS_ADMIN` but does not persist by itself here; correctness depends on later superblock commit. The hard-link comment is important: it deliberately uses `d_fsdata` instead of inode number for firmware-visible boot target identity.

## `sources/bpf-next/fs/hfsplus/options.c`
- Mount/reconfigure option parser and mount-option printer for HFS+.
- Important symbols/config: `hfs_param_spec[]`, `hfsplus_fill_defaults()`, `hfsplus_parse_param()`, `hfsplus_show_options()`. Supported options include `creator`, `type`, `umask`, `uid`, `gid`, `part`, `session`, `nls`, `decompose`, `barrier`, and `force`.
- Dependencies/integration: built on `fs_context`/`fs_parser`; writes into `struct hfsplus_sb_info` flags and fields consumed later by mount, unicode conversion, partition lookup, and writeback behavior.
- Risks/study notes: only `force` is honored during reconfigure; `fsparam_flag_no` means `nodecompose`/`nobarrier` semantics come from negation handling, so the naming is easy to misread; `creator`/`type` require exactly 4 bytes and are copied raw into `u32` storage.

## `sources/bpf-next/fs/hfsplus/part_tbl.c`
- Parses legacy Macintosh partition maps to locate the HFS/HFS+ partition start and size before normal mount processing.
- Important symbols: on-disk `struct new_pmap` and `struct old_pmap`; parsers `hfs_parse_old_pmap()`, `hfs_parse_new_pmap()`, exported `hfs_part_find()`.
- Dependencies/integration: uses `hfsplus_submit_bio()` for sector reads and `hfsplus_min_io_size()` for buffer sizing; `sbi->part` constrains selection of a specific partition entry.
- Risks/study notes: matching is very literal (`"Apple_HFS"` in new map, `"TFS1"` in old map); iteration assumes 512-byte partition entries and contiguous map blocks; bad media or unusual partition types fall back to `-ENOENT`, so mount behavior depends on wrapper/super code handling that cleanly.

## `sources/bpf-next/fs/hfsplus/super.c`
- Filesystem lifecycle core: inode allocation/free, `iget`, mount/fill-super, remount policy, sync/commit, delayed writeback scheduling, unmount teardown, and module registration.
- Important symbols: `hfsplus_iget()`, `hfsplus_fill_super()`, `hfsplus_sync_fs()`, `hfsplus_commit_superblock()`, `hfsplus_mark_mdb_dirty()`, `hfsplus_prepare_volume_header_for_commit()`, `hfsplus_fs_type`, `hfsplus_context_ops`.
- Dependencies/integration: orchestrates everything else: options parsing, raw volume-header reads, B-tree open/close, allocation/root/hidden-dir inode loading, xattr handlers, NLS setup, metadata writeout, and delayed work/RCU cleanup.
- Risks/study notes: mount policy forces read-only on unclean, soft-locked, or journaled volumes unless `force`; hidden-directory creation mutates catalog/security state during mount; `hfsplus_system_write_inode()` writes volume-header forks and optionally B-trees under nested lock classes; delayed sync relies on queued work and later explicit barrier flushes for persistence guarantees.

## `sources/bpf-next/fs/hfsplus/tables.c`
- Pure data file containing the Unicode normalization/case-fold machinery used by HFS+ name comparison and conversion.
- Important symbols: `hfsplus_case_fold_table[]`, `hfsplus_decompose_table[]`, `hfsplus_compose_table[]`; these encode Apple/HFS+ case folding and decomposition/composition mappings, including Hangul and many script-specific combinations.
- Dependencies/integration: consumed by `unicode.c` for case-insensitive compare, decomposition, recomposition, hashing, and Linux/HFS+ filename translation.
- Risks/study notes: this is effectively a binary data asset in C source form; correctness is table-driven, so off-by-one/index corruption would be catastrophic and hard to debug. Large static arrays also make review difficult; practical study should focus on lookup patterns in `unicode.c` rather than line-by-line table contents.

## `sources/bpf-next/fs/hfsplus/unicode.c`
- Implements HFS+ Unicode semantics: case-folded/raw compare, HFS+ <-> Linux name conversion, decomposition/composition, dentry hashing, and dentry comparison.
- Important symbols: `hfsplus_strcasecmp()`, `hfsplus_strcmp()`, `hfsplus_uni2asc_str()`, `hfsplus_uni2asc_xattr_str()`, `hfsplus_asc2uni()`, `hfsplus_hash_dentry()`, `hfsplus_compare_dentry()`, plus helpers for Hangul handling and compatibility remapping (`/` <-> `:`, `0` <-> `U+2400`).
- Dependencies/integration: depends on `hfsplus_*_table[]`, `struct nls_table` callbacks, superblock flags `HFSPLUS_SB_NODECOMPOSE` and `HFSPLUS_SB_CASEFOLD`, and is wired into dentry ops and catalog key/name processing.
- Risks/study notes: many paths clamp overlong on-disk string lengths and keep going with `pr_err`; conversion behavior is highly flag-dependent and easy to misread because `NODECOMPOSE` disables normalization; `uni2char/char2uni` failures degrade to `'?'` in some paths; `hfsplus_compare_dentry()` returns lexical `-1/0/1`, which is fine for its internal ordering logic but worth remembering when tracing VFS use.

## `sources/bpf-next/fs/hfsplus/unicode_test.c`
- KUnit suite covering Unicode string compare, conversion, hashing, and dentry comparison behaviors with mocked `super_block`/`nls_table` environments.
- Important symbols: fixture helpers (`setup_mock_str_env()`, `setup_mock_sb()`, `test_uni2char()`, `test_char2uni()`), broad test groups for `hfsplus_strcasecmp/strcmp`, `hfsplus_uni2asc`, `hfsplus_asc2uni`, `hfsplus_hash_dentry`, and `hfsplus_compare_dentry`.
- Dependencies/integration: directly exercises exported-for-KUnit functions from `unicode.c`; uses `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`, mock superblock flags, and simple ASCII-centric NLS stubs.
- Risks/study notes: coverage is good for flag behavior, length bounds, colon/slash mapping, and ASCII paths, but limited for real multibyte NLS behavior and most non-ASCII normalization tables. Some comments are slightly misleading, e.g. “no decomposition” while the setup clears `HFSPLUS_SB_NODECOMPOSE`, which in implementation actually enables decomposition.
