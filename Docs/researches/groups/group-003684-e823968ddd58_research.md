## `sources/bpf-next/fs/xfs/libxfs/xfs_attr.c`
- Purpose: top-level XFS xattr orchestration. It chooses shortform vs single-leaf vs node/tree handling, owns the transaction-facing `get`/`set`/`remove`/`replace` flow, and drives the deferred attr state machine via `xfs_attr_set_iter`.
- Important symbols:
  - `xfs_inode_hasattr`, `xfs_attr_is_leaf`: format detection helpers used throughout the stack.
  - `xfs_attr_get[_ilocked]`, `xfs_attr_set`: public entry points for lookup and mutation.
  - `xfs_attr_calc_size`, `xfs_attr_set_resv`: transaction reservation / block estimation for local vs remote values.
  - `xfs_attr_set_iter`: central delayed-op state machine over `enum xfs_delattr_state`.
  - `xfs_attr_setname`, `xfs_attr_removename`, `xfs_attr_replacename`: shortcut-to-shortform fast paths with fallback to deferred intents.
  - `xfs_attr_save_rmt_blk` / `xfs_attr_restore_rmt_blk`: preserve old remote-value location during replace.
  - `xfs_attr_intent_cache`: slab cache for deferred attr work items.
- Dependencies:
  - Calls into shortform helpers in `xfs_attr_leaf.c`/`xfs_attr_sf.h`, leaf/tree helpers in `xfs_attr_leaf.c`, remote-value handling in `xfs_attr_remote.c`, and parent-pointer hashing/validation in `xfs_parent.*`.
  - Relies on XFS transaction, bmap, deferred-op, inode extent-loading, and da-btree infrastructure.
- Integration role: this is the policy/control layer above leaf/tree implementations. It translates VFS-style attr operations into XFS-specific staged updates, including crash-safe replace flows using `XFS_ATTR_INCOMPLETE`.
- Risks:
  - `xfs_attr_is_leaf` intentionally cannot distinguish “single leaf + remote blocks” from true node format, so callers must tolerate conversion retries.
  - Replace/remove correctness depends on tightly ordered state transitions and on the sequential layout of enum values noted in the header.
  - `xfs_attr_fillstate` is stubbed out under `#if 0`; comments say buffer-path save/refill optimization is currently disabled.
  - Remote-value updates span multiple transactions; correctness depends on incomplete-flag flips and explicit remote-block invalidation/removal.
- Study notes:
  - Read this first for control flow, then map each state to the leaf/remote helpers it invokes.
  - `xfs_attr_complete_op` is the key “phase transition” helper for two-step replace operations, especially parent-pointer replace.

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr.h`
- Purpose: shared xattr interface and state definitions for libxfs. It defines list context, delayed-operation context, public prototypes, and the attr state machine contract.
- Important symbols/configuration:
  - `ATTR_MAX_VALUELEN`: 64KiB user/kernel limit for values and attr-list buffers.
  - `struct xfs_attr_list_context`: iteration/output state for listing xattrs.
  - `struct xfs_attr_intent`: deferred-op payload, including `xattri_da_state`, `xattri_da_args`, remote-allocation progress, and op flags.
  - `enum xfs_delattr_state`: all deferred set/remove/replace states.
  - `xfs_attr_is_shortform`, `xfs_attr_init_add_state`, `xfs_attr_init_remove_state`, `xfs_attr_init_replace_state`: inline state-selection helpers.
  - `xfs_attr_sethash`: canonical hash setup using namespace-aware hashing.
- Dependencies:
  - Depends on inode, transaction, da-args, bmap extent types, and namespace bits/macros defined elsewhere.
  - Hashing delegates to `xfs_attr_hashval` in `xfs_attr.c`.
- Integration role: establishes the ABI between top-level attr orchestration and lower-level leaf/remote routines. The inline state initializers encode assumptions used directly by `xfs_attr_set_iter`.
- Risks:
  - Enum sequencing is semantically significant; comments explicitly say add/remove states must stay adjacent for replace setup.
  - `xfs_attr_init_add_state` assumes null attr fork only occurs in pure-remove completion paths.
  - The long state-machine comments are documentation, not executable checks; drift between diagram and code would be hard to detect automatically from this file alone.
- Study notes:
  - The diagrams are useful for understanding why attr replace can start from remove or add depending on logging mode.
  - `xfs_attr_intent_op()` is the small but important decoder for attr intent type flags.

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_leaf.c`
- Purpose: implementation of shortform conversion, leaf-block storage, leaf verification, leaf add/remove/lookup/getvalue, split/rebalance/unbalance, and incomplete-flag management.
- Important symbols/configuration:
  - On-disk/in-core header conversion: `xfs_attr3_leaf_hdr_from_disk`, `xfs_attr3_leaf_hdr_to_disk`.
  - Verifiers and buf ops: `xfs_attr3_leaf_verify`, `xfs_attr3_leaf_header_check`, `xfs_attr3_leaf_buf_ops`.
  - Namespace/value matching: `xfs_attr_match`, `xfs_attr_copy_value`.
  - Shortform helpers: `xfs_attr_shortform_create`, `xfs_attr_sf_findname`, `xfs_attr_shortform_replace`, `xfs_attr_shortform_add`, `xfs_attr_sf_removename`, `xfs_attr_shortform_getvalue`, `xfs_attr_shortform_to_leaf`, `xfs_attr3_leaf_to_shortform`.
  - Leaf-tree transitions: `xfs_attr3_leaf_to_node`, `xfs_attr3_leaf_split`, `xfs_attr3_leaf_toosmall`, `xfs_attr3_leaf_unbalance`.
  - Core leaf ops: `xfs_attr3_leaf_lookup_int`, `xfs_attr3_leaf_add`, `xfs_attr3_leaf_remove`, `xfs_attr3_leaf_getvalue`.
  - Incomplete-bit transitions: `xfs_attr3_leaf_setflag`, `xfs_attr3_leaf_clearflag`, `xfs_attr3_leaf_flipflags`.
- Dependencies:
  - Heavy use of da-btree state/path helpers, transaction buffer logging, mount geometry, inode fork resizing, remote-value I/O, and parent-pointer semantics.
  - Uses CRC/v5 metadata support for leaf headers and owner/UUID checks.
- Integration role: this is the storage-engine layer for inline/leaf xattrs and the leaf half of the attr btree. `xfs_attr.c` uses it for format-specific operations; da-btree code uses split/join support.
- Risks:
  - 64KiB blocksize support is subtle: `firstused` is 32-bit in-core but 16-bit on disk, with `XFS_ATTR3_LEAF_NULLOFF` as a sentinel.
  - `xfs_attr3_leaf_lookup_int` must cope with duplicate hash values and corruption; a wrong `args->index` propagates into insert/remove logic.
  - Comments marked `GROT` show known rough edges, especially around dropping incomplete entries and format-detection ambiguity.
  - Several operations depend on compaction/freemap correctness; verifier coverage helps, but rebalance/move logic is intricate.
- Study notes:
  - The add/remove path is easiest to follow if you separately track three regions: header, sorted entry array, and backward-growing name/value area.
  - `xfs_attr_shortform_bytesfit` is the critical bridge between inode literal-area constraints and attr format conversion.

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_leaf.h`
- Purpose: header for leaf/shortform attr helpers and the in-core leaf-header representation.
- Important symbols:
  - `struct xfs_attr3_icleaf_hdr`: normalized leaf header with 32-bit `firstused`.
  - Public leaf APIs for conversion, lookup, add/remove, split/shrink, buffer reads, and header translation.
- Dependencies:
  - Exposes interfaces used by `xfs_attr.c`, da-btree code, remote-value code, and list code.
  - Depends on on-disk leaf structs/macros declared elsewhere.
- Integration role: formalizes the boundary between attr orchestration and leaf implementation. The 32-bit `firstused` comment explains a core invariant relied on by the `.c` file.
- Risks:
  - Callers must respect ownership/index invariants when using `xfs_attr3_leaf_clearflag` / `flipflags`.
  - API surface mixes shortform, leaf, and shrink/grow helpers; misuse could skip needed format checks.
- Study notes:
  - This header is a compact map of the main leaf behaviors; pair it with `xfs_attr_leaf.c` when tracing a set/remove flow.

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_remote.c`
- Purpose: storage and retrieval of out-of-line xattr values stored in attribute-fork extents rather than inside leaf blocks.
- Important symbols/configuration:
  - `xfs_attr3_rmt_buf_space`, `xfs_attr3_rmt_blocks`: size math for remote values, including v5 header overhead.
  - `xfs_attr3_rmt_buf_ops` and verifier helpers: CRC/UUID/owner/block-offset validation for remote-value buffers.
  - Copy helpers: `xfs_attr_rmtval_copyout`, `xfs_attr_rmtval_copyin`.
  - Runtime ops: `xfs_attr_rmtval_get`, `xfs_attr_rmt_find_hole`, `xfs_attr_rmtval_set_value`, `xfs_attr_rmtval_invalidate`, `xfs_attr_rmtval_remove`.
  - Deferred helpers: `xfs_attr_rmtval_find_space`, `xfs_attr_rmtval_set_blk`.
- Dependencies:
  - Uses bmap mapping/allocation/unmap, raw buffer I/O, mount geometry, transaction state, and health-marking paths.
  - Called from leaf/node mutation paths in `xfs_attr.c` and `xfs_attr_leaf.c`.
- Integration role: decouples large value storage from attr metadata updates. Attr metadata records remote block location; this file performs the direct block I/O and extent lifecycle.
- Risks:
  - Remote attr buffers must never participate in normal metadata logging because max-sized buffers can exceed log-format assumptions; the file comment explains this explicitly.
  - Correctness depends on owner/offset/size/header checks per block, plus synchronous writes before clearing `XFS_ATTR_INCOMPLETE`.
  - `xfs_attr_rmtval_remove` is intentionally incremental and may return `-EAGAIN`; callers must preserve state and retry.
  - Error translation around `-ENODATA` to `-EIO` avoids confusion with “attribute not found”.
- Study notes:
  - The remote path is easiest to understand as two parallel concerns: extent management in the attr fork and per-block serialization/verification of value payloads.
  - `NULLCOMMITLSN` handling is important for log-recovery safety even though these buffers are not logged normally.

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_remote.h`
- Purpose: declarations for remote xattr value helpers plus a convenience max-blocks helper.
- Important symbols:
  - `xfs_attr3_rmt_blocks`, `xfs_attr3_max_rmt_blocks`.
  - Deferred-operation helpers `xfs_attr_rmtval_set_blk` and `xfs_attr_rmtval_find_space`.
  - Data-path helpers `xfs_attr_rmtval_get`, `set_value`, `invalidate`, `remove`.
- Dependencies:
  - Shared by top-level attr orchestration and leaf code.
- Integration role: exposes the remote-value subsystem as a separate layer from leaf metadata handling.
- Risks:
  - The header is minimal, so sequencing rules live in callers; e.g. `find_space` must precede block allocation and value write.
- Study notes:
  - Use this as the index for remote-value lifecycle: size calculation, allocation, write, invalidate, remove.

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr_sf.h`
- Purpose: shortform xattr layout helpers for attributes stored inline in the inode attr fork.
- Important symbols/configuration:
  - `xfs_attr_sf_sort_t`: temporary sort record for hash-ordered attr listing.
  - `XFS_ATTR_SF_ENTSIZE_MAX`: 8-bit max representable combined name/value component length.
  - Inline helpers for sizing and walking variable-length shortform entries: `xfs_attr_sf_entsize_byname`, `xfs_attr_sf_entsize`, `xfs_attr_sf_firstentry`, `xfs_attr_sf_nextentry`, `xfs_attr_sf_endptr`.
- Dependencies:
  - Assumes shortform structs and endian helpers from other XFS headers.
  - Used by shortform logic in `xfs_attr.c` and `xfs_attr_leaf.c`.
- Integration role: this header provides the low-level layout math needed for inline add/remove/scan and for shortform-to-leaf conversion.
- Risks:
  - Entry lengths are encoded in `uint8_t`, so callers must reject larger names/values before encoding.
  - Pointer arithmetic over packed variable-sized records is central; corruption or bad size math would cascade quickly.
- Study notes:
  - This file is small but foundational: nearly all shortform code relies on these traversal and sizing primitives.

## `sources/bpf-next/fs/xfs/libxfs/xfs_bit.c`
- Purpose: generic bitmap helpers used by non-realtime XFS code.
- Important symbols:
  - `xfs_bitmap_empty`: returns 1 if every word is zero.
  - `xfs_contig_bits`: counts contiguous set bits starting at `start_bit`.
  - `xfs_next_bit`: finds the next set bit from `start_bit`, or `-1`.
- Dependencies:
  - Uses bit/word macros from `xfs_bit.h` and kernel bit primitives like `ffz`/`ffs`.
- Integration role: utility layer, not xattr-specific. Included in this work item likely because attr/metadata code depends on broader XFS bit utilities.
- Risks:
  - APIs measure bitmap size in words, not bytes or bits; misuse would silently mis-scan.
  - Logic relies on internal word-size macros such as `BIT_TO_WORD_SHIFT` and `NBWORD` being consistent with map element type.
- Study notes:
  - `xfs_contig_bits` and `xfs_next_bit` both mask off the prefix of the starting word first, then scan whole words; that pattern explains the offset arithmetic.

## `sources/bpf-next/fs/xfs/libxfs/xfs_bit.h`
- Purpose: public bit-manipulation helpers and prototypes for XFS bitmap utilities.
- Important symbols/configuration:
  - Mask helpers: `xfs_mask64hi`, `xfs_mask32lo`, `xfs_mask64lo`.
  - Bit-position helpers: `xfs_highbit32/64`, `xfs_lowbit32/64`.
  - Prototypes for `xfs_bitmap_empty`, `xfs_contig_bits`, `xfs_next_bit`.
- Dependencies:
  - Uses kernel `fls`, `fls64`, `ffs` primitives and integer types.
- Integration role: shared utility header for code that needs compact bit scanning/masking without open-coding kernel primitives.
- Risks:
  - Shift helpers assume caller passes sensible `n`; there is no guard here for undefined shift counts.
  - `xfs_lowbit64` manually splits the 64-bit value into halves, so callers should expect `-1` when no bits are set.
- Study notes:
  - This header is straightforward; the main thing to remember is the return convention: bit index or `-1` if none set.
