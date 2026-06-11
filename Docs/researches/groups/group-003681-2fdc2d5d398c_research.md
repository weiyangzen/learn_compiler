## `sources/bpf-next/fs/ufs/namei.c`
Purpose: VFS name/inode operations for UFS directories: lookup, create, link, unlink, mkdir/rmdir, symlink, mknod, rename.

Important symbols/configuration:
- `ufs_add_nondir()` centralizes non-directory create/link finalization and rollback.
- `ufs_lookup()` resolves names via `ufs_inode_by_name()` and `ufs_iget()`, then returns `d_splice_alias()`.
- `ufs_create()`, `ufs_mknod()`, `ufs_symlink()` allocate new inodes with `ufs_new_inode()`, assign inode/file/aops tables, dirty the inode, then link it into the directory.
- `ufs_mkdir()` increments parent link count up front, creates `"."`/`".."` via `ufs_make_empty()`, and returns `NULL` on success because mkdir inode ops return `struct dentry *`.
- `ufs_rename()` only accepts `RENAME_NOREPLACE`; directory renames update `..` via `ufs_dotdot()` / `ufs_set_link()`.

Dependencies:
- Internal UFS helpers from `ufs.h` and `util.h`: directory entry search/update, inode allocation, address-space ops, special-device encoding.
- VFS helpers: `d_instantiate*`, `inode_*link_count`, `page_symlink()`, `simple_symlink_inode_operations`.

Integration role:
- Binds UFS to Linux VFS through `ufs_dir_inode_operations`.
- Relies on lower-level directory-format and inode-write code elsewhere; this file is the policy/transaction layer for namespace changes.

Risks:
- `ufs_symlink()` branches between fast/slow symlink based on `s_maxsymlinklen`; incorrect superblock metadata would affect on-disk layout choice.
- `ufs_rename()` has multiple link-count and directory-entry update paths; failures after partial progress are sensitive.
- `idmap` and `excl` parameters are unused in visible code, so ownership/mapped-ids behavior must be handled elsewhere.

Study notes:
- Read together with `dir.c`, `inode.c`, and `ialloc.c` to follow full create/remove flows.
- The file closely mirrors classic Unix fs patterns: link-count bookkeeping before/after directory entry mutation is the main thing to track.

## `sources/bpf-next/fs/ufs/super.c`
Purpose: UFS superblock lifecycle, mount/remount parsing, on-disk superblock/cylinder-group loading, sync, exportfs hooks, and module registration.

Important symbols/configuration:
- Mount parameters:
  - `ufstype=` parsed via `ufs_param_ufstype`.
  - `onerror=` parsed via `ufs_param_onerror`.
- `ufs_fill_super()` is the core mount path:
  - initializes `ufs_sb_info` / `ufs_sb_private_info`
  - selects format defaults by `s_flavour`
  - reads superblock with retry logic for changed fragment/superblock sizes and NeXTstep offsets
  - detects endianness by probing `fs_magic`
  - validates block/fragment sizes and clean-state bits
  - populates cached geometry/format fields in `uspi`
  - loads root inode and optional cylinder-group state.
- `ufs_setup_cstotal()` / `ufs_put_cstotal()` normalize stats placement differences between UFS variants.
- `ufs_read_cylinder_structures()` and `ufs_put_super_internal()` manage in-memory cylinder-group summaries.
- `ufs_mark_sb_dirty()` queues delayed superblock sync work; `ufs_sync_fs()` writes time/state/stat totals.
- Export support uses `ufs_nfs_get_inode()`, `ufs_fh_to_dentry()`, `ufs_fh_to_parent()`, `ufs_get_parent()`.

Dependencies:
- Linux mount API (`fs_context`, `fs_parser`), VFS/superblock APIs, buffer cache, workqueues, exportfs.
- UFS-specific disk-layout accessors from `ufs_fs.h`, endian helpers from `swab.h`, state accessors from `util.h`.

Integration role:
- This is the main bridge from block device + mount options to a live UFS instance.
- It sets `s_op`, `s_export_op`, max file size, timestamp ranges, and module registration via `ufs_fs_type`.

Risks:
- Variant handling is dense: `s_flavour`, `s_flags`, endian selection, and differing stat/state field locations all interact.
- Error paths in `ufs_fill_super()` are long and format-specific; cleanup correctness matters.
- Several ufstypes are forcibly read-only; a wrong `ufstype=` can still reach parsing and potentially misinterpret disk data before rejection/warnings.
- Delayed sync means superblock updates are not written immediately after every mutation.

Study notes:
- The key mental model is “probe format defaults, read raw superblock, then overwrite cached geometry with on-disk values.”
- `ufs_max_bytes()` shows how UFS1/UFS2 pointer fanout is turned into VFS `s_maxbytes`.
- `CONFIG_UFS_DEBUG` adds rich structure dumps; useful when correlating disk layout with parsed fields.

## `sources/bpf-next/fs/ufs/swab.h`
Purpose: Endianness conversion layer for on-disk UFS fields.

Important symbols/configuration:
- `BYTESEX_LE` / `BYTESEX_BE` select filesystem byte order.
- `fs16_to_cpu`, `fs32_to_cpu`, `fs64_to_cpu` and inverse `cpu_to_fs*` convert `__fs16/__fs32/__fs64`.
- `fs16_add/sub` and `fs32_add/sub` perform endian-correct in-place arithmetic on on-disk fields.

Dependencies:
- `UFS_SB(sbp)->s_bytesex` from `ufs.h`.
- Kernel endian helpers like `le32_to_cpu`, `be64_to_cpu`.

Integration role:
- Used throughout UFS parsing and writeback code to make disk-layout structs portable across host endianness.

Risks:
- All correctness depends on `s_bytesex` being set before any field access.
- Helpers assume only big-endian or little-endian UFS; mixed/odd byte orders are explicitly unsupported.

Study notes:
- This header is foundational for almost every visible UFS source file.
- In-place add/sub helpers are especially relevant for bitmap/counter mutation code.

## `sources/bpf-next/fs/ufs/ufs.h`
Purpose: Internal UFS interface header defining in-memory superblock/inode state, mount-flavour constants, debug macro, and cross-file function declarations.

Important symbols/configuration:
- `struct ufs_sb_info` stores runtime fs state: cached cylinder groups, flavour/error policy, delayed sync work, lock state.
- `struct ufs_inode_info` extends `struct inode` with on-disk block/symlink union, flags, synchronization, and lookup hinting.
- Mount/error constants:
  - `UFS_MOUNT_ONERROR_*`
  - `UFS_MOUNT_UFSTYPE_*`
- `UFSD()` debug macro is gated by `CONFIG_UFS_DEBUG`.
- Accessors: `UFS_SB()`, `UFS_I()`.
- Geometry helpers: `ufs_dtog()` and `ufs_dtogd()`.

Dependencies:
- Depends on on-disk types from `ufs_fs.h` and VFS types from included Linux headers.
- Declares interfaces implemented across `balloc.c`, `dir.c`, `file.c`, `ialloc.c`, `inode.c`, `super.c`.

Integration role:
- Central contract between UFS source files; all visible implementation files include it.

Risks:
- `ufs_inode_info.i_u1` layout differs for UFS1 vs UFS2; callers must branch on fs magic before interpreting it.
- `work_queued` is protected by `work_lock`; misuse elsewhere would race delayed sync scheduling.

Study notes:
- This header is the best entry point for understanding the subsystem’s internal object model.
- The function declarations map the rest of the UFS codebase into logical areas: allocation, directories, file ops, inode ops, superblock ops.

## `sources/bpf-next/fs/ufs/ufs_fs.h`
Purpose: UFS on-disk ABI header: constants, macros, directory/inode/superblock/cylinder-group structs, and cached private-info structs.

Important symbols/configuration:
- On-disk constants and search offsets:
  - `UFS_MAGIC`, `UFS2_MAGIC`, HP-specific magic values
  - `SBLOCK_*`, `SBLOCKSEARCH`
  - `UFS_ROOTINO`, `UFS_MAXNAMLEN`, `UFS_LINK_MAX`
- Format/encoding flags packed into `ufs_sb_info.s_flags`:
  - directory entry encoding (`UFS_DE_*`)
  - uid encoding (`UFS_UID_*`)
  - superblock state encoding (`UFS_ST_*`)
  - cylinder-group encoding (`UFS_CG_*`)
  - fs type (`UFS_TYPE_UFS1/UFS_TYPE_UFS2`)
- Disk-layout structs:
  - `ufs_dir_entry`
  - `ufs_csum`, `ufs2_csum_total`, `ufs_csum_core`
  - `ufs_cylinder_group`, `ufs_old_cylinder_group`
  - `ufs_inode`, `ufs2_inode`
  - split superblock views: `ufs_super_block_first/second/third`
- In-memory cached geometry:
  - `struct ufs_cg_private_info`
  - `struct ufs_sb_private_info`
- Many address/geometry macros depend on a local `uspi` variable (`ufs_cgstart`, `ufs_inotofsba`, `ufs_blkoff`, etc.).

Dependencies:
- Uses `__fs16/__fs32/__fs64` bitwise types and `div64` helpers.
- Consumed by all UFS implementation files.

Integration role:
- This file defines the ABI boundary to disk and the cached derived geometry used at runtime.

Risks:
- Macro-heavy API assumes caller-local identifiers like `uspi` and sometimes `sb`; misuse is easy.
- Split superblock structs encode disk layout very literally; packing/alignment assumptions matter.
- UFS1/UFS2 and vendor-flavour overlays share fields at different offsets, so wrong flavour/endianness interpretation is dangerous.

Study notes:
- Treat `ufs_sb_private_info` as the normalized runtime view of the raw superblock.
- The split `first/second/third` superblock structs explain why `super.c` reads multi-fragment superblocks and accesses fields through helpers.

## `sources/bpf-next/fs/ufs/util.c`
Purpose: Small UFS utility implementations for buffer-head aggregation, special-device encoding, and folio acquisition.

Important symbols/configuration:
- `_ubh_bread_()` and `ubh_bread_uspi()` read a multi-fragment UFS structure into `struct ufs_buffer_head`.
- `ubh_brelse*`, `ubh_mark_buffer_dirty()`, `ubh_sync_block()`, `ubh_bforget()`, `ubh_buffer_dirty()` manage those aggregated buffers.
- `ufs_get_inode_dev()` / `ufs_set_inode_dev()` translate device numbers between Linux `dev_t` and UFS on-disk encoding, with Sun/Sunx86 special handling.
- `ufs_get_locked_folio()` fetches/reads and locks a folio, ensures buffer_heads exist, and handles truncate races.

Dependencies:
- Buffer cache APIs (`sb_bread`, `mark_buffer_dirty`, `write_dirty_buffer`).
- Endian/state helpers from `swab.h` and `ufs.h`.
- Page cache/folio helpers from the VFS.

Integration role:
- Supports superblock/cylinder-group IO and special inode handling used by other UFS files.

Risks:
- Multi-fragment reads are bounded by `UFS_MAXFRAG`; oversized requests fail silently with `NULL`.
- `ufs_get_locked_folio()` logs hard-coded error text mentioning `ufs_change_blocknr`, suggesting older/copied diagnostics.
- Device-number encoding is format-sensitive; wrong `s_flags` would corrupt special inode interpretation.

Study notes:
- The `ufs_buffer_head` abstraction is important because many UFS on-disk objects span multiple fragments.
- Read alongside `util.h` for the accessor macros that sit on top of these buffer helpers.

## `sources/bpf-next/fs/ufs/util.h`
Purpose: Inline helper layer over UFS disk-layout structs, buffer abstractions, bitmaps, fragment accounting, and on-disk pointer access.

Important symbols/configuration:
- Superblock state accessors:
  - `ufs_get_fs_state()`, `ufs_set_fs_state()`
  - `ufs_get_fs_npsect()`, `ufs_get_fs_qbmask()`, `ufs_get_fs_qfmask()`
- Directory-entry helpers:
  - `ufs_get_de_namlen()`, `ufs_set_de_namlen()`, `ufs_set_de_type()`
- Inode uid/gid helpers handling OLD/44BSD/EFT encodings.
- Buffer accessors:
  - `UCPI_UBH()`, `USPI_UBH()`
  - `ubh_get_usb_first/second/third()`
  - `ubh_get_addr{8,16,32,64}()`
  - bitmap mutation/search macros (`ubh_setbit`, `ubh_find_next_zero_bit`, etc.)
- Fragment/block helpers:
  - `ubh_isblockset`, `ubh_clrblock`, `ubh_setblock`
  - `ufs_fragacct()`
- Data-pointer helpers abstract UFS1 vs UFS2 block pointer width.
- `ufs_get_seconds()` returns wrapped unsigned 32-bit time for superblock/group timestamps.

Dependencies:
- Requires `swab.h`, `ufs_fs.h`, and caller-visible `uspi`/`sb` locals for many macros.
- Uses kernel bitmap helpers like `find_next_zero_bit_le`.

Integration role:
- Encapsulates most low-level layout quirks so higher-level UFS code can stay readable.

Risks:
- Several comments say “XXX this seems wrong” for 44BSD dirent name-length handling; this is an explicit hotspot.
- Macros such as `ubh_get_addr16/32/64` are subtle and easy to misuse because they bake in size/shift assumptions.
- Inline time helper intentionally wraps at 32 bits; callers must understand the Y2038/Y2106 comment.

Study notes:
- This header is where most UFS “format quirks” live.
- The UFS1/UFS2 pointer abstraction helpers are especially relevant when tracing inode block mapping code.

## `sources/bpf-next/fs/unicode/Kconfig`
Purpose: Kconfig entries for the Unicode normalization subsystem and its KUnit tests.

Important symbols/configuration:
- `CONFIG_UNICODE`: tristate core support for UTF-8 normalization and casefolding.
- `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST`: tristate test target, depends on `UNICODE && KUNIT`, defaults with `KUNIT_ALL_TESTS`.

Dependencies:
- Kernel Kconfig system; runtime/test build gating only.

Integration role:
- Controls whether the normalization core, generated data table module, and tests are built.

Risks:
- As a tristate, the data table may be a module, so runtime symbol loading paths in the code must handle load/unload correctly.

Study notes:
- This config is paired directly with `fs/unicode/Makefile` and `utf8-core.c`’s `symbol_request()` behavior.

## `sources/bpf-next/fs/unicode/Makefile`
Purpose: Build rules for the Unicode normalization runtime, generated data table, host generator, and KUnit tests.

Important symbols/configuration:
- `obj-y += unicode.o` when `CONFIG_UNICODE` is set to built-in or module.
- `obj-$(CONFIG_UNICODE) += utf8data.o` builds the generated/shipped data blob as a separate object/module piece.
- `obj-$(CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST) += tests/utf8_kunit.o`.
- `unicode-y := utf8-norm.o utf8-core.o` defines the main composite object.
- `REGENERATE_UTF8DATA=1` switches from copying `utf8data.c_shipped` to generating `utf8data.c` via host tool `mkutf8data`.

Dependencies:
- Host program `mkutf8data`.
- Unicode Character Database text files when regeneration is enabled.

Integration role:
- Separates stable runtime code from the large generated table and optional tests.

Risks:
- Regeneration depends on a specific set of UCD files being present and named as expected.
- The checked-in shipped table is the default source of truth in normal builds; generator changes do nothing unless regeneration is explicitly requested.

Study notes:
- The build is intentionally two-stage: small runtime plus externally generated big data blob.
- Useful path to study after this file: `mkutf8data.c` then `utf8-core.c`’s dynamic table loading.

## `sources/bpf-next/fs/unicode/mkutf8data.c`
Purpose: Host-side generator for `utf8data.c`, producing compact trie tables for Unicode NFDI and NFDICF normalization plus self-verification.

Important symbols/configuration:
- Input files/defaults: `DerivedAge.txt`, `DerivedCombiningClass.txt`, `DerivedCoreProperties.txt`, `UnicodeData.txt`, `CaseFolding.txt`, `NormalizationCorrections.txt`, `NormalizationTest.txt`.
- Core data structures:
  - `struct unicode_data`: per-codepoint age/ccc/decomposition/casefold state.
  - `struct tree` / `struct node`: trie construction, pruning, indexing, emission metadata.
- Pipeline:
  - parse ages/ccc/decompositions/casefold/ignorables/corrections
  - algorithmically add Hangul decomposition
  - recursively expand decompositions (`nfdi_decompose`, `nfdicf_decompose`)
  - build per-version tries (`trees_init`, `trees_populate`, `trees_reduce`)
  - verify lookup correctness (`trees_verify`) and normalization behavior (`normalization_test`)
  - emit C source (`write_file`).
- Runtime-aligned concepts are duplicated here: trie node byte encoding, leaf format, cursor normalization algorithm.

Dependencies:
- Standard C library only; this is a host tool, not kernel runtime code.
- Output must match runtime expectations in `utf8-norm.c` / `utf8n.h`.

Integration role:
- Generates the ABI-like data tables consumed by the in-kernel normalization implementation.

Risks:
- Large global arrays (`unicode_data[0x110000]`, per-tree `leafindex[0x110000]`) make memory footprint significant during generation.
- Many parser paths assume UCD input format stability and use fixed small buffers / fixed decomposition array size `19`.
- The generator and runtime duplicate complex trie semantics; divergence would be hard to detect without tests.

Study notes:
- The file is effectively both compiler and oracle for the runtime table format.
- The most important parts to understand first are leaf encoding, trie emission, and `utf8byte()`’s canonical-combining-class scan model.
- `normalization_test()` only validates NFDI against `NormalizationTest.txt`; casefold behavior is verified structurally and later by KUnit.

## `sources/bpf-next/fs/unicode/tests/utf8_kunit.c`
Purpose: KUnit coverage for Unicode normalization, casefolding, comparison, and supported-version checks.

Important symbols/configuration:
- Test vectors:
  - `nfdi_test_data[]` for canonical decomposition / ordering.
  - `nfdicf_test_data[]` for casefolded normalization.
- Helpers wrap runtime APIs:
  - local `utf8len()` uses `utf8nlen(..., (size_t)-1)`
  - local `utf8cursor()` uses `utf8ncursor(..., (unsigned int)-1)`
- Test cases:
  - `check_utf8_nfdi()`
  - `check_utf8_nfdicf()`
  - `check_utf8_comparisons()`
  - `check_supported_versions()`
- Fixture:
  - `init_test_ucd()` loads `utf8_load(UTF8_LATEST)`
  - `exit_test_ucd()` unloads via `utf8_unload()`.

Dependencies:
- Public Unicode API in `<linux/unicode.h>`.
- Internal normalization declarations from `../utf8n.h`.
- Built only with `CONFIG_UNICODE_NORMALIZATION_KUNIT_TEST`.

Integration role:
- Verifies the runtime normalization stack against representative decompositions, canonical ordering, casefolding, and version-table behavior.

Risks:
- Tests are representative, not exhaustive; they do not cover invalid UTF-8 extensively or generator/runtime drift in uncommon codepoints.
- Supported-version expectations are hard-coded to visible table-era assumptions.

Study notes:
- Good companion to `utf8-core.c` and `utf8-norm.c` because it exercises the public API surface the rest of the kernel would call.
- The explicit byte vectors make normalization behavior easier to reason about than the generator code.

## `sources/bpf-next/fs/unicode/utf8-core.c`
Purpose: Public kernel-facing Unicode normalization/casefold API wrappers, table loading/unloading, hashing helpers, and version parsing.

Important symbols/configuration:
- Validation/comparison:
  - `utf8_validate()`
  - `utf8_strncmp()`
  - `utf8_strncasecmp()`
  - `utf8_strncasecmp_folded()`
- Transformation:
  - `utf8_casefold()`
  - `utf8_normalize()`
  - `utf8_casefold_hash()`
- Table management:
  - `utf8_load(version)` allocates `unicode_map`, requests `utf8_data_table` symbol, verifies version support, selects per-normalization table offsets.
  - `utf8_unload()` drops the symbol reference and frees the map.
- `utf8_parse_version()` parses `major.minor.revision` into `UNICODE_AGE()`.

Dependencies:
- Runtime normalization primitives from `utf8n.h`: `utf8nlen`, `utf8ncursor`, `utf8byte`, version-table structs.
- Kernel module symbol loader: `symbol_request()` / `symbol_put()`.
- Name hashing helpers from `<linux/stringhash.h>`.

Integration role:
- This is the exported API surface used by filesystems and tests; it hides trie/table internals behind `struct unicode_map`.

Risks:
- `utf8_load()` depends on the generated table symbol being available as built-in/module; misconfiguration yields runtime failure.
- Most APIs return `-EINVAL` on malformed UTF-8 or buffer exhaustion, so callers must not conflate invalid data with unequal strings.
- `utf8_casefold()` / `utf8_normalize()` require caller-provided destination sizing.

Study notes:
- This file is thin by design; most algorithmic behavior lives in `utf8-norm.c`.
- The separation between public API and data-table selection is clear here: load once, then reuse `unicode_map` for all operations.

## `sources/bpf-next/fs/unicode/utf8-norm.c`
Purpose: Runtime trie walker and streaming normalizer for UTF-8 NFDI/NFDICF.

Important symbols/configuration:
- `utf8version_is_supported()` checks requested Unicode age against the loaded table.
- Local trie/leaf format mirrors the generator’s encoding.
- `utf8nlookup()` walks the compact trie for a codepoint, validates UTF-8, and synthesizes Hangul decomposition leaves algorithmically.
- `utf8nlen()` computes normalized length without materializing output.
- `utf8ncursor()` initializes a streaming normalization cursor.
- `utf8byte()` is the core iterator:
  - validates UTF-8
  - expands decompositions
  - handles “too new” characters by treating them as CCC 0
  - performs canonical combining-class ordering through repeated scans.

Dependencies:
- `struct unicode_map`, `struct utf8data_table`, and exported declarations from `utf8n.h`.
- Generated `utf8_data_table` layout must match the encoding assumed here.

Integration role:
- This is the algorithmic engine behind all public APIs in `utf8-core.c`.

Risks:
- Generator/runtime format coupling is strict; any encoding mismatch breaks lookup silently or catastrophically.
- Canonical ordering is implemented by repeated rescans, which is simple and streaming-friendly but subtle to reason about.
- Hangul handling is special-cased and must stay consistent with generator-side placeholder semantics.

Study notes:
- The two most important routines are `utf8nlookup()` and `utf8byte()`.
- The runtime only knows about bytes/leaf metadata; higher-level semantics like comparison and hashing are layered in `utf8-core.c`.
- Some helpers are exported only when KUnit is modular, which shows the intended test seam.

## `sources/bpf-next/fs/unicode/utf8n.h`
Purpose: Shared internal header for the Unicode normalization runtime and generated data table.

Important symbols/configuration:
- API declarations:
  - `utf8version_is_supported()`
  - `utf8nlen()`
  - `utf8ncursor()`
  - `utf8byte()`
- `struct utf8cursor` carries streaming normalization state, including scan restart state and a small Hangul scratch leaf buffer.
- Table ABI:
  - `struct utf8data { maxage, offset }`
  - `struct utf8data_table` with age table, per-normalization table arrays, and raw trie blob.
- `extern const struct utf8data_table utf8_data_table;` is the generated symbol loaded by `utf8-core.c`.

Dependencies:
- `<linux/unicode.h>` for `struct unicode_map` and `enum utf8_normalization`.
- Shared by `utf8-core.c`, `utf8-norm.c`, generated `utf8data.c`, and tests.

Integration role:
- Defines the contract between generated data, runtime engine, and public API layer.

Risks:
- This header is effectively an ABI between generator output and runtime consumer; field order and semantics must stay aligned.
- Cursor fields are intentionally low-level; external misuse would be easy, though the file is internal-oriented.

Study notes:
- If studying the Unicode subsystem, this header is the compact map of the runtime architecture: one loaded table, two normalization modes, one streaming cursor API.
