# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_acl.c

## Purpose
`archive_acl.c` is libarchive's core in-memory ACL engine. It owns ACL entry storage, canonicalization of POSIX mode bits versus explicit ACL entries, serialization to text, parsing from text, and iteration/reset helpers used by archive entry, read-disk, and write-disk code.

## Important APIs/Data Structures
- Core state from `archive_acl_private.h`: `struct archive_acl` and linked `struct archive_acl_entry`.
- Lifecycle APIs: `archive_acl_clear()`, `archive_acl_copy()`.
- Mutation APIs: `archive_acl_add_entry()`, `archive_acl_add_entry_w_len()`, internal `archive_acl_add_entry_len_l()`.
- Query/iteration APIs: `archive_acl_count()`, `archive_acl_types()`, `archive_acl_reset()`, `archive_acl_next()`.
- Text conversion APIs: `archive_acl_to_text_w()`, `archive_acl_to_text_l()`.
- Parsing APIs: `archive_acl_from_text_w()`, `archive_acl_from_text_l()`, `archive_acl_from_text_nl()`.
- Internal helpers:
  `acl_special()` maps standard access ACL entries into `mode`;
  `acl_new_entry()` appends/deduplicates linked-list nodes;
  `archive_acl_text_want_type()` selects POSIX.1e vs NFSv4 rendering;
  parser helpers (`isint*`, `ismode*`, `is_nfs4_*`, `next_field*`) tokenize and validate text forms.
- Static permission tables: `nfsv4_acl_perm_map[]`, `nfsv4_acl_flag_map[]`.

## Control Flow
- Adding entries first passes through `acl_special()`. Standard access entries for owner/group/other are folded into `acl->mode` and not stored as linked-list nodes.
- Non-special entries are allocated via `acl_new_entry()`, which also updates `acl_types`.
- `archive_acl_reset()` computes whether iteration should expose synthesized owner/group/other access entries before linked-list traversal.
- `archive_acl_next()` emits the three synthetic POSIX access entries first when requested, then walks the explicit linked list.
- Text generation is two-phase: `archive_acl_text_len()` computes exact buffer size, then `archive_acl_to_text_w()` or `archive_acl_to_text_l()` emits entries with style flags controlling separators, Solaris syntax, compact NFSv4 syntax, default prefixes, and optional numeric IDs.
- Parsing is symmetric: `archive_acl_from_text_*()` tokenizes each record, distinguishes POSIX.1e vs NFSv4 grammar, validates tags/perms/flags/types, converts names/IDs, adds entries, tracks seen ACL types, and finishes with `archive_acl_reset()`.

## Dependencies
- Internal headers: `archive_acl_private.h`, `archive_entry.h`, `archive_private.h`.
- String/name handling depends on `archive_mstring` and optional `archive_string_conv`.
- Wide-character parsing/formatting depends on `wchar_t`, `wmemcmp`, and locale-aware name conversion.
- Error grading uses `ARCHIVE_OK`, `ARCHIVE_WARN`, `ARCHIVE_FAILED`, and `ARCHIVE_FATAL`.

## Integration Points
- Archive entry code uses this module as the backing representation for stored ACLs.
- Disk ACL adapters, such as the Darwin-specific implementation in this subset, consume `archive_acl_reset()` and `archive_acl_next()` when materializing platform ACL objects.
- Public ACL text interchange is centralized here, so any code importing/exporting ACL text flows through this file rather than duplicating parsers.

## Risks
- Dual representation is subtle: standard POSIX access permissions live in `mode`, not the linked list, so callers that inspect only explicit entries can miss effective permissions.
- NFSv4 and POSIX.1e ACLs are intentionally not mixable in one text rendering pass; mixed type state returns failure paths.
- Parsing accepts multiple dialects, including Solaris extensions and comments, which increases edge-case complexity.
- Memory pressure or string-conversion failures can downgrade results from `OK` to `WARN`/`FATAL`, especially when names cannot be converted.

## Test/Build Signals
- Clang static analyzer hooks are present (`assert` under `__clang_analyzer__`), signaling prior attention to parser corner cases.
- The implementation contains explicit buffer-overrun sanity checks after text emission and aborts through `__archive_errx()` if internal length accounting breaks.
- Build behavior depends on wide-char support and internal string-conversion support; no standalone test harness is embedded here.
