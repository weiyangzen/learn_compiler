# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_format_pax.c

## Purpose

This file implements POSIX pax tar writing in both full interchange and restricted modes. Its job is to write a ustar-compatible main header when possible, synthesize `x` extended headers when metadata or naming constraints exceed ustar limits, and handle modern tar edge cases such as UTF-8 metadata, ACLs, xattrs, sparse files, and Apple copyfile metadata.

## Important APIs/Data Structures

- `struct pax`: central writer state holding payload counters, transient extended-header buffers (`pax_header`, `sparse_map`, `l_url_encoded_name`), sparse block lists, UTF-8 conversion state, `opt_binary`, and xattr emission flags.
- `struct sparse_block`: linked-list node describing hole/data runs for sparse payload filtering.
- `archive_write_set_format_pax()` and `archive_write_set_format_pax_restricted()`: install the writer and choose the archive format flavor.
- `archive_write_pax_options()`: handles `hdrcharset` and `xattrheader`.
- `archive_write_pax_header()`: large orchestration routine that decides whether extended headers are needed, emits auxiliary Apple metadata entries, constructs pax key/value records, writes optional `x` header entries, and finally writes the main ustar header.
- `add_pax_attr*()` helpers: serialize scalar, binary, and timestamp pax attributes with correct length prefixes.
- `archive_write_pax_header_xattrs()` and `add_pax_acl()`: project xattrs and ACLs into pax header keys.
- Sparse helpers `sparse_list_add()`, `sparse_list_clear()`, and `archive_write_pax_data()`: translate libarchive sparse maps into GNU pax sparse metadata and body filtering.
- `__archive_write_format_header_ustar()`: reused from the ustar writer to format the main tar headers.

## Control Flow

1. `archive_write_set_format_pax()` allocates `struct pax`, enables both libarchive and SCHILY xattr key families by default, and registers callbacks. The restricted variant reuses the same setup and only changes the reported format ID/name.
2. `archive_write_pax_header()` validates the pathname, selects UTF-8 or binary header encoding, and normalizes directory pathnames.
3. If Apple metadata exists, it synthesizes a `._` sidecar entry and recursively writes it through the same pax writer path before handling the original entry.
4. The function clones the entry, resets sparse state, probes path/link/user/group encodings, and falls back to binary mode when conversion fails.
5. It decides whether an extended pax header is required based on:
   - non-ASCII or overlength names
   - large UID/GID/device numbers or file sizes
   - timestamps outside ustar limits or with nanoseconds
   - file flags, ACLs, xattrs, sparse data, symlink type metadata
6. When required, it accumulates pax attributes in `pax_header`, including GNU sparse metadata and SCHILY/LIBARCHIVE metadata keys.
7. It formats the main entry's ustar header, then optionally writes an auxiliary `x` header entry containing `pax_header`.
8. It writes the main header, rewrites the caller-visible stored size back to the real payload size, and initializes sparse/padding accounting.
9. `archive_write_pax_data()` first emits a sparse map if present, then streams only non-hole extents of the user payload.
10. `archive_write_pax_finish_entry()` pads the archive record and frees any remaining sparse-list nodes. `archive_write_pax_close()` writes two null tar trailer blocks.

## Dependencies

- tar-layer reuse: `__archive_write_format_header_ustar()` from the ustar implementation
- libarchive core: `archive.h`, `archive_entry.h`, `archive_private.h`, `archive_write_private.h`
- locale conversion and metadata extraction: `archive_entry_locale.h`, `archive_entry_*_l()` accessors, ACL/xattr/sparse/copyfile entry APIs
- internal unsupported-type helper from `archive_write_set_format_private.h`

## Integration Points

- This file is the most feature-rich tar writer in the subset and acts as the compatibility bridge between generic `archive_entry` metadata and a mostly-ustar-compatible on-disk representation.
- It integrates directly with xattr, ACL, sparse-file, birthtime, symlink-type, and Mac metadata support in `archive_entry`.
- It reuses the ustar formatter rather than maintaining a separate tar header encoder.
- Restricted pax mode is a policy layer on top of the same machinery, suppressing extended headers when ustar can already represent the entry.

## Risks

- `archive_write_pax_header()` is very large and multi-responsibility, so maintenance risk is high; subtle metadata interactions can regress unrelated features.
- Recursive Apple metadata handling doubles header overhead and makes failure paths more complex.
- Sparse handling relies on accurate coordination between sparse-map metadata, sparse-list filtering, and finish-entry padding; any mismatch can corrupt subsequent entries.
- Charset fallback to binary mode preserves bytes but may reduce interoperability with readers expecting strict UTF-8 pax headers.
- Dual xattr key families (`LIBARCHIVE.xattr.*` and `SCHILY.xattr.*`) improve compatibility but increase output variability and reader expectations.

## Test/Build Signals

- Important behavioral coverage includes restricted vs full pax, long/non-ASCII paths, large numeric fields, ACL/xattr serialization, sparse files, Apple metadata, and symlink type metadata.
- The sparse path has multiple distinct signals: correct `GNU.sparse.*` keys, sparse map emission before data, hole skipping, and final block padding.
- Build/runtime feature sensitivity is high because many paths depend on optional metadata support present in `archive_entry`.
- Successful interop with ustar-compatible readers when no extension is needed is a key regression signal, since that is the point of restricted pax mode.
