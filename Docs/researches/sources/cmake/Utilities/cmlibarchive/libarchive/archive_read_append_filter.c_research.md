# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_append_filter.c

## Purpose
This file provides explicit filter-chain construction APIs for callers that want to append a known decompression filter instead of relying on automatic filter bidding.

## Important APIs / Data Structures
- `archive_read_append_filter(struct archive *, int code)`: maps a filter code to the corresponding `archive_read_support_filter_*()` registration routine, locates its bidder, creates a new `archive_read_filter`, and initializes it.
- `archive_read_append_filter_program()`: convenience wrapper for program-based filters.
- `archive_read_append_filter_program_signature()`: registers an external program filter with an optional signature, finds the program bidder, appends a filter node, and stores the final runtime filter name back into the bidder.
- Works directly with `struct archive_read`, `struct archive_read_filter_bidder`, and `struct archive_read_filter`.

## Control Flow
- `archive_read_append_filter()` first switches on the requested filter code. For normal built-in filters, it records the bidder name string and calls the corresponding support-registration routine. `ARCHIVE_FILTER_NONE` is treated as a no-op. `ARCHIVE_FILTER_PROGRAM` is rejected because external programs need the separate program-specific API.
- After registration, it scans the bidder array for a matching bidder name, allocates a new `archive_read_filter`, inserts it at the head of `a->filter`, and calls the bidder’s `init` hook.
- If initialization fails, it calls `__archive_read_free_filters(a)` and returns `ARCHIVE_FATAL`.
- On success it sets `a->bypass_filter_bidding = 1`, which tells `archive_read_open1()` in `archive_read.c` to preserve the manually assembled chain and only append the terminal `"none"` filter.
- `archive_read_append_filter_program_signature()` follows the same chain-building flow, but it identifies the dynamically registered program bidder by looking for a slot with `data` set and `name == NULL` before initialization.

## Dependencies
- Depends on `archive.h`, `archive_private.h`, and `archive_read_private.h`.
- Relies on filter support registration routines such as `archive_read_support_filter_gzip()`, `archive_read_support_filter_xz()`, and `archive_read_support_filter_program_signature()` defined in other translation units.
- Uses standard allocation and string helpers, including `calloc`, `strcpy`, and `strcmp`.

## Integration Points
- Consumed by callers that know the compression stack in advance and want to skip runtime bidding.
- Integrates directly with `archive_read_open1()` in `archive_read.c`, which detects `bypass_filter_bidding` and only appends the base `"none"` reader beneath the manually built chain.
- Shares filter cleanup with the generic teardown path in `archive_read.c`.

## Risks
- The built-in filter lookup depends on string names matching the bidder registration names exactly; any mismatch causes an internal-programmer error.
- On init failure the function frees the whole filter chain, not just the new node, so callers must assume the reader is no longer partially usable.
- The `strcpy`-into-`char str[20]` pattern is safe for the current hardcoded names but brittle if longer names are added later.
- Program filters are discovered using the special `data && !name` convention, which is implicit and easy to break if the bidder registration contract changes.

## Test / Build Signals
- The filter code switch covers many optional compression backends, so build coverage depends on support-registration functions being present in the linked libarchive build.
- Error messages distinguish invalid API use (`ARCHIVE_ERRNO_PROGRAMMER`) from memory exhaustion, which helps negative-path tests.
- Successful behavior should be validated with both built-in and external-program filters, especially to ensure `bypass_filter_bidding` interacts correctly with `archive_read_open1()`.
