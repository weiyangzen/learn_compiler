# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_support_format_mtree.c

## Purpose
This file implements libarchive's mtree manifest reader. Unlike binary archive readers, it consumes a textual specification that describes filesystem entries and optionally maps them to real files on disk. The reader parses global `/set` and `/unset` directives, supports standard and NetBSD `mtree -D` layout variants, normalizes attributes into `archive_entry` objects, and can optionally open/stat the referenced filesystem objects to fill in missing metadata and stream file contents.

## Important APIs/data structures
- Top-level callbacks:
  - `archive_read_support_format_mtree`
  - `archive_read_format_mtree_options`
  - `mtree_bid`
  - `read_header`
  - `read_data`
  - `skip`
  - `cleanup`
- Core state:
  - `struct mtree`: owns the manifest line buffer, parsed entry list, current directory cursor for relative entries, optional open file descriptor for the current contents source, link resolver, and format/checkfs settings.
  - `struct mtree_entry`: one parsed specification entry with its path, flags for "full path" and "used", duplicate-chain linkage, and per-entry option list.
  - `struct mtree_option`: linked list node storing one raw `key` or `key=value` token.
- Main parsing helpers:
  - Detection/bidding: `detect_form`, `bid_entry`, `bid_keyword_list`, `bid_keyword`
  - Manifest ingestion: `read_mtree`, `readline`, `process_global_set`, `process_global_unset`, `process_add_entry`
  - Entry realization: `parse_file`, `parse_line`, `parse_keyword`, `parse_escapes`
  - Utility parsing: `parse_device`, `parse_digest`, `mtree_atol`

## Control flow
Registration allocates `struct mtree`, initializes RB-tree support, sets `checkfs` off by default, and registers the callbacks.

The bid path first recognizes the explicit `#mtree` signature. If that is absent, `detect_form` heuristically inspects multiple lines looking for valid mtree syntax. It accepts both the common form with pathname first and the NetBSD form-D variant where pathname is last. This lets the format participate in auto-detection despite being plain text.

The first `read_header` call triggers full manifest ingestion through `read_mtree`. That routine reads the entire mtree file into memory because one logical entry may be described by multiple non-adjacent lines and later lines override earlier ones. Parsing steps are:
- read a logical line with `readline`, including backslash-newline continuation handling;
- skip blanks and comments;
- process `/set` and `/unset` to update global default options;
- otherwise call `process_add_entry`, which creates an `mtree_entry`, copies in the pathname, parses escape sequences, and merges the current global options onto the entry's own option list.

After the manifest is loaded, `read_header` iterates through parsed entries. It updates `current_dir` when encountering `..` in relative mode, skips already-consumed records, and calls `parse_file` to materialize the next `archive_entry`.

`parse_file` applies options from the selected line via `parse_line`, then, for full-path entries, merges any later duplicate full-path records from the RB tree so that "last one wins" behavior is preserved. For relative entries it builds the pathname by appending to `current_dir`.

If `checkfs` is enabled, `parse_file` then couples the manifest to the real filesystem:
- chooses the source path from `contents=` or the entry pathname,
- opens the file when appropriate,
- stats or lstats the object,
- verifies that manifest type and filesystem type agree,
- fills unspecified device IDs, uid/gid, mtime, nlink, perms, size, inode, and dev from disk,
- passes the entry through `archive_entry_linkify` to resolve hardlink relationships.

`parse_keyword` is the central keyword decoder. It handles content paths, device IDs, flags, gid/gname, inode, symlink target, digests, octal mode, nlink, resdevice, size, timestamps, type, uid/uname, and special flags such as `optional`, `ignore`, and `nochange`. Unsupported or malformed keys usually degrade to `ARCHIVE_WARN`.

Once an entry is active, `read_data` reads bytes from the opened backing file descriptor into an internal buffer. If no backing file is open, it returns `ARCHIVE_EOF`, which is normal for manifest-only entries like directories or symlinks. `skip` just closes any open contents file.

## Dependencies
- Platform/system APIs: `open`, `read`, `close`, `lstat`/`stat`, and mode/device macros from `sys/stat.h`, `fcntl.h`, and related platform wrappers.
- Libarchive internals:
  - `archive_rb.h` for full-path entry deduplication/lookup,
  - `archive_entry_private.h` and `archive_entry_linkresolver_*`,
  - `archive_pack_dev.h` for portable device-number decoding,
  - `archive_string.h` and core reader internals.
- Build portability is influenced by feature macros such as `HAVE_LSTAT`, `HAVE_STRNLEN`, and per-platform `struct stat` timestamp field variants.

## Integration points
- Exposes a reader option: `checkfs`. When enabled, mtree becomes partly a filesystem reader instead of just a manifest parser.
- Emits `ARCHIVE_FORMAT_MTREE` and the `"mtree"` format name.
- Integrates with libarchive's link resolver so separate manifest entries can be converted into hardlink relationships after on-disk stat data is known.
- Uses manifest `contents=` to redirect data reads away from the nominal entry pathname, which is important for packaging workflows that describe one tree while reading bytes from another location.

## Risks
- This reader is intentionally stateful and eager: it loads the full manifest into memory before yielding the first entry. Large or malicious mtree files therefore have memory-pressure implications, mitigated only partially by line-length limits.
- Detection is heuristic for unsigned text input. Another structured text file with several mtree-like lines could bid positively.
- `checkfs` substantially changes behavior by touching the live filesystem. That introduces environmental nondeterminism, permission failures, type mismatches, and host-dependent metadata into what would otherwise be pure manifest parsing.
- Relative-entry semantics depend on `current_dir` mutation and special handling of `..`. Bugs there would rewrite subsequent pathnames incorrectly.
- Full-path entry merging uses RB-tree lookup plus duplicate chains and only supports merging other full-path entries. Mixed full/relative descriptions of the same logical file are intentionally not canonicalized.
- The parser accepts many keywords but silently ignores some content such as `cksum` and `tags`, while malformed values often downgrade to warnings. Consumers relying on strict validation should verify how warnings are surfaced.

## Test/build signals
- The file contains explicit parser hardening:
  - maximum logical line length,
  - non-printable character rejection,
  - overflow-aware integer parsing in `mtree_atol`,
  - digest-length and hex validation.
- Build results vary with portability macros for `strnlen`, `lstat`, timestamp field names, and descriptor flags such as `O_CLOEXEC`.
- High-value tests should cover:
  - signature-based and heuristic bidding,
  - classic and form-D manifest syntax,
  - `/set` and `/unset`,
  - escape handling and line continuations,
  - duplicate full-path entries with last-one-wins semantics,
  - `checkfs=off` manifest-only behavior,
  - `checkfs=on` metadata fill-in and `contents=` indirection,
  - optional entries missing on disk,
  - device parsing, digests, symlinks, and type mismatches,
  - long-line and malformed-key failure paths.
