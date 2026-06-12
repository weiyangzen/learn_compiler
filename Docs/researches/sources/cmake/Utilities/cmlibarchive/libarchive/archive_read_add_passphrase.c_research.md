# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_read_add_passphrase.c

## Purpose
This file manages passphrase storage and iteration for encrypted archive readers. It lets callers register explicit passphrases or a callback, rotates through candidates when decryption fails, and caches callback-supplied passphrases for later retries.

## Important APIs / Data Structures
- `archive_read_add_passphrase()`: validates and appends a new passphrase to the reader’s linked list.
- `archive_read_set_passphrase_callback()`: stores a callback and opaque client data for on-demand passphrase retrieval.
- `__archive_read_reset_passphrase()`: resets the candidate counter before a new entry starts decryption attempts.
- `__archive_read_next_passphrase()`: returns the next candidate passphrase, rotating the list and invoking the callback when necessary.
- Internal helpers `add_passphrase_to_tail()`, `remove_passphrases_from_head()`, `insert_passphrase_to_head()`, and `new_read_passphrase()` maintain a singly linked list of `struct archive_read_passphrase`.

## Control Flow
- `archive_read_add_passphrase()` only accepts calls in `ARCHIVE_STATE_NEW`. It rejects `NULL` or empty strings, allocates a node with `new_read_passphrase()`, and appends it to the tail pointer stored in `a->passphrases.last`.
- `archive_read_set_passphrase_callback()` also requires `ARCHIVE_STATE_NEW` and simply records the callback and its client data.
- Consumers preparing to decrypt a new entry call `__archive_read_reset_passphrase()`, which sets `candidate = -1`.
- `__archive_read_next_passphrase()` interprets `candidate` as iteration state:
  - `< 0`: count the current list and start with the head.
  - `> 1`: rotate the current head to the tail and try the new head.
  - `== 1`: all list candidates have failed; rotate once more for stable order and fall through to callback lookup.
  - `== 0`: no list candidate remains.
- If no cached candidate is available and a callback is installed, the callback is invoked. A non-`NULL` result is copied into a new list node, inserted at the head, and becomes the sole immediate candidate.

## Dependencies
- Depends on `archive_read_private.h` for `struct archive_read`, passphrase list fields, and archive error helpers.
- Uses standard allocation/string routines such as `malloc`, `free`, and `strdup`.
- Expects encryption-capable format modules elsewhere in libarchive to call `__archive_read_reset_passphrase()` and `__archive_read_next_passphrase()`.

## Integration Points
- The passphrase list is initialized by `archive_read_new()` in `archive_read.c`.
- Format readers for ZIP, RAR, 7zip, and similar encrypted formats consume this API indirectly through the private helper functions.
- `_archive_read_free()` in `archive_read.c` zeroes and frees the stored passphrases, so this file’s allocations are tied to the main reader lifecycle.

## Risks
- Callback-provided passphrases are cached permanently for the archive lifetime, which is convenient but means memory usage can grow if a callback keeps returning distinct strings.
- The candidate rotation logic is subtle; changes can accidentally starve one passphrase, reorder retries unexpectedly, or call the callback too often.
- Empty-string rejection is enforced here, so formats that want to distinguish empty from absent passphrases cannot use this path as-is.
- Sensitive strings remain in memory until reader teardown, relying on later cleanup code to zero them.

## Test / Build Signals
- `archive_check_magic()` limits both public setters to `ARCHIVE_STATE_NEW`, so state-misuse tests should be straightforward.
- Return codes cleanly distinguish recoverable validation failure (`ARCHIVE_FAILED`) from allocation failure (`ARCHIVE_FATAL`).
- The logic is self-contained and mostly deterministic, making it a good target for unit tests that validate list rotation, callback fallback, and repeated entry resets.
