# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_mtree.c

## Purpose

This file implements mtree manifest writing rather than binary archive storage. It collects incoming `archive_entry` objects into a canonical directory tree, computes optional checksums and digests for regular files, and emits either modern or classic mtree text output with optional `/set` global attribute compression.

## Important APIs/Data Structures

- `struct mtree_entry`: canonical in-memory node for one path, storing normalized path components, metadata fields, optional `dir_info`, and optional `reg_info`.
- `struct dir_info`: per-directory tree state, including an rb-tree of children and traversal links.
- `struct reg_info`: per-regular-file checksum and digest storage.
- `struct mtree_writer`: global writer state holding the root tree, current entry, output buffers, active checksum contexts, keyword mask, classic/indent flags, and `/set` attribute-compression state.
- `struct attr_counter` / `struct attr_counter_set`: frequency counters used to choose repeated child attributes that can be emitted through global `/set` directives.
- `archive_write_set_format_mtree()` and `archive_write_set_format_mtree_classic()`: install modern or classic mtree behavior.
- `archive_write_mtree_header()`: normalizes the current entry into an `mtree_entry`, inserts it into the in-memory tree, and initializes checksum contexts for regular files.
- `archive_write_mtree_data()` / `archive_write_mtree_finish_entry()`: update and finalize per-file checksums.
- `write_mtree_entry_tree()`: deferred tree traversal that actually serializes the textual mtree at close time.
- `archive_write_mtree_options()`: toggles emitted keyword families, indentation, directory-only mode, and `/set` usage.

## Control Flow

1. `archive_write_set_format_mtree_default()` allocates `struct mtree_writer`, initializes buffers and the registration list, sets default keyword masks, and registers callbacks.
2. Each `archive_write_mtree_header()` call:
   - writes the `#mtree` preamble on the first entry
   - skips non-directories when `dironly` is enabled
   - converts the entry into a normalized `mtree_entry`
   - inserts it into an rb-tree-backed directory hierarchy, creating virtual parent directories if needed
   - starts digest/checksum tracking for regular files
3. `archive_write_mtree_data()` does not emit payload bytes. It only limits `entry_bytes_remaining` and feeds regular-file data into checksum/digest contexts.
4. `archive_write_mtree_finish_entry()` finalizes checksum state and stores the results back into the node's `reg_info`.
5. Actual manifest emission is deferred until `archive_write_mtree_close()`, which traverses the stored tree via `write_mtree_entry_tree()`.
6. During traversal, the writer may collect child attribute frequencies, emit `/set` or `/unset` lines, serialize entries through `write_mtree_entry()`, and in classic mode emit `..` markers with `write_dot_dot_entry()`.
7. `archive_write_mtree_close()` also disables last-block padding because mtree output is plain text.
8. `archive_write_mtree_free()` releases the full registered entry list, buffers, and attribute counters.

## Dependencies

- libarchive entry/core APIs from `archive.h`, `archive_entry.h`, `archive_entry_private.h`, `archive_write_private.h`
- string and tree utilities: `archive_string.h`, `archive_rb.h`
- digest backends via `archive_digest_private.h`
- libc time and allocation support

## Integration Points

- This writer uses the same `archive_write` lifecycle as binary formats but intentionally defers nearly all output until `close`, making it integration-heavy with buffering and tree ownership.
- It consumes `archive_entry` digests when present through `mtree_copy_ae_digests()` and otherwise computes them from streamed file data.
- Optional digest support is compiled through `ARCHIVE_HAS_MD5`, `ARCHIVE_HAS_SHA*`, and `ARCHIVE_HAS_RMD160` feature macros.
- The tree insertion logic normalizes pathnames and synthesizes virtual directories, so it acts as a structural adapter between unordered archive entries and hierarchical mtree output.

## Risks

- Memory use grows with the full set of entries because the writer stores the entire manifest tree before emitting output.
- Path canonicalization and virtual-directory insertion are complex; duplicate or irregular path inputs can stress merge/exchange logic.
- Digest support is feature-macro dependent, and unsupported algorithms silently clear keyword bits at runtime.
- Because data callbacks do not emit bytes, callers expecting streaming output semantics may be surprised by the close-time-only write behavior.
- Classic mode and `/set` compression add additional traversal-state complexity and can be sensitive to ordering or attribute-frequency assumptions.

## Test/Build Signals

- Important coverage includes modern vs classic mtree, `dironly`, `indent`, `/set` emission, duplicate-path handling, virtual-directory insertion, and all enabled digest keywords.
- Close-time output is the primary behavioral signal because that is when the manifest is actually serialized.
- Build signals depend on which digest backends are compiled in; the file conditionally compiles multiple checksum paths.
- The writer explicitly calls `archive_write_set_bytes_in_last_block(&a->archive, 1)`, so no block padding should appear in the final text output.
