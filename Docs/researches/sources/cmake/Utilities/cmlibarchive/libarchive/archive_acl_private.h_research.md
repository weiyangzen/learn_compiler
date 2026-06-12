# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_acl_private.h

## Purpose
`archive_acl_private.h` declares libarchive's internal ACL representation and the private API used by ACL parsing, text formatting, and platform ACL adapters. It is the contract that `archive_acl.c` implements and that disk/archive entry code consumes.

## Important APIs/Data Structures
- `struct archive_acl_entry`:
  linked-list node with `type`, `tag`, `permset`, `id`, and `archive_mstring name`.
- `struct archive_acl`:
  aggregate state with stored `mode`, list head/current pointer, iteration state, cached text buffers, and a bitmask of stored ACL types.
- Declared operations:
  `archive_acl_clear()`, `archive_acl_copy()`, `archive_acl_count()`, `archive_acl_types()`, `archive_acl_reset()`, `archive_acl_next()`.
- Entry addition/parsing/formatting surface:
  `archive_acl_add_entry()`, `archive_acl_add_entry_w_len()`, `archive_acl_add_entry_len()`,
  `archive_acl_to_text_w()`, `archive_acl_to_text_l()`,
  `archive_acl_from_text_w()`, `archive_acl_from_text_l()`, `archive_acl_from_text_nl()`.

## Control Flow
The header itself is declarative, but its API shape implies the module lifecycle: construct/clear -> add or parse entries -> reset for iteration -> iterate with `archive_acl_next()` -> optionally serialize to text. Cached `acl_text` and `acl_text_w` fields show that textual forms are maintained inside the aggregate rather than as external temporary buffers.

## Dependencies
- Restricted to internal libarchive builds via `__LIBARCHIVE_BUILD`.
- Includes `archive_string.h` for `archive_mstring`.
- Uses `mode_t`, `wchar_t`, `size_t`, `ssize_t`, and forward declarations of `struct archive` and `struct archive_string_conv` from surrounding internal headers.

## Integration Points
- `archive_acl.c` is the primary implementation.
- Disk ACL translation layers rely on `archive_acl_reset()`/`archive_acl_next()` to convert abstract ACLs into OS-native ACL objects.
- Any archive entry code that stores ACL state must embed or own `struct archive_acl`.

## Risks
- This header exposes mutable internal state directly; invariants such as linked-list ownership, `acl_state` semantics, and mode-vs-list normalization depend on disciplined callers.
- Cached text pointers imply manual lifetime management and invalidate-on-mutation behavior, which can be a source of stale-pointer bugs if misused outside the core module.

## Test/Build Signals
- The hard `#error` guard documents that this is not part of the public API.
- No inline logic or assertions are present; validation happens in `archive_acl.c`.
