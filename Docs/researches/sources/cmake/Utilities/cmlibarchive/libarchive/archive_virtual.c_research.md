# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_virtual.c

## Purpose
This file provides the thin public dispatch layer that routes generic libarchive API calls through the active archive object’s vtable. It is the abstraction boundary that lets read/write implementations share a common external API.

## Important APIs/Data Structures
- Filter query wrappers: `archive_filter_code`, `archive_filter_count`, `archive_filter_name`, `archive_filter_bytes`.
- Lifetime wrappers: `archive_free`, `archive_write_close`, `archive_read_close`, `archive_write_free`, `archive_read_free`, plus compatibility aliases `archive_write_finish` and `archive_read_finish`.
- Write-path wrappers: `archive_write_fail`, `archive_write_header`, `archive_write_finish_entry`, `archive_write_data`, `archive_write_data_block`.
- Read-path wrappers: `archive_read_next_header`, `archive_read_next_header2`, `archive_read_data_block`.
- Depends on the `struct archive_vtable` embedded in `struct archive`.

## Control Flow
Nearly every function is a direct one-line vtable dispatch after optional trivial prework. `archive_free` null-checks its argument. `archive_write_fail` force-sets `ARCHIVE_STATE_FATAL`. `archive_write_header` increments `a->file_count` before delegating. `archive_write_data_block` is the main guarded path: if the vtable slot is absent, it records an error, sets fatal state, and returns `ARCHIVE_FATAL`; otherwise it dispatches normally. Compatibility functions for libarchive < 4 simply forward old names to the new free functions.

## Dependencies
- Includes `archive.h`, `archive_entry.h`, and `archive_private.h`.
- Requires correctly initialized vtables from concrete read/write constructors such as `archive_write_new`.
- Uses `archive_set_error` and archive state constants from private headers.

## Integration Points
- `archive_write.c` installs the write-side vtable consumed here.
- Reader implementations provide parallel vtables for the read-side wrappers.
- Public API consumers call these wrappers, not the private implementation functions directly.

## Risks
- The file assumes non-`NULL` `a->vtable` for live archive objects; misuse of partially initialized archives will crash before any graceful error path.
- `archive_write_header` increments `file_count` before delegated failure, so callers interpreting the count as “successfully written entries” need to understand it is really an attempted-entry counter.
- `archive_write_data_block` escalates unsupported operations to fatal state, which prevents fallback behavior once called.

## Test/Build Signals
- Minimal logic means most validation comes from integration tests that exercise concrete reader/writer implementations through the public API.
- Backward-compatibility aliases guarded by `ARCHIVE_VERSION_NUMBER < 4000000` should remain covered until the 4.0 API cleanup lands.
- Error-path coverage around unsupported `archive_write_data_block` is useful because it is one of the few nontrivial branches here.
