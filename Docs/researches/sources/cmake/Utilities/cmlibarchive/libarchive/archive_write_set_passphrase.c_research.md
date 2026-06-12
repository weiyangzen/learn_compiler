# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_write_set_passphrase.c

## Purpose
This file provides the write-side passphrase API for libarchive. It stores an explicit passphrase, supports a one-shot passphrase callback, and exposes an internal accessor used by encrypted archive writers such as ZIP.

## Important APIs/Data Structures
- `archive_write_set_passphrase(struct archive *, const char *)`: validates state and stores a concrete passphrase.
- `archive_write_set_passphrase_callback(struct archive *, void *, archive_passphrase_callback *)`: registers deferred passphrase retrieval.
- `__archive_write_get_passphrase(struct archive_write *)`: internal accessor that returns the cached passphrase or resolves it from the callback.
- `set_passphrase(struct archive_write *, const char *)`: local helper that rejects empty strings, duplicates the passphrase, frees the previous one, and reports allocation failures.
- `struct archive_write`: expected to own `passphrase`, `passphrase_callback`, and `passphrase_client_data`.

## Control Flow
1. `archive_write_set_passphrase` checks `ARCHIVE_WRITE_MAGIC` and `ARCHIVE_STATE_NEW`, then delegates to `set_passphrase`.
2. `set_passphrase` rejects `NULL` or empty input with `ARCHIVE_FAILED`, frees any previously stored passphrase, duplicates the new one with `strdup`, and returns `ARCHIVE_FATAL` on allocation failure.
3. `archive_write_set_passphrase_callback` also requires the writer to still be in `ARCHIVE_STATE_NEW`, then stores the callback pointer and client data.
4. `__archive_write_get_passphrase` first returns a previously cached passphrase if present. Otherwise, if a callback is registered, it calls the callback, passes the result through `set_passphrase`, and then clears the callback fields so retrieval is one-shot.

## Dependencies
- `archive_write_private.h` for `struct archive_write`.
- `archive_check_magic` and `archive_set_error` from libarchive core.
- Standard allocation and `strdup`; `errno` is used for reporting `ENOMEM`.

## Integration Points
- Encrypted writers call `__archive_write_get_passphrase` at the point they actually need key material, which allows delayed prompting through the callback path.
- The state restriction to `ARCHIVE_STATE_NEW` means clients must configure passphrases before header writing begins.
- Error strings from this file propagate directly into user-visible failures for encryption setup.

## Risks
- The callback path ignores the return code from `set_passphrase`; if the callback returns `NULL`, empty, or if duplication fails, the function simply returns `a->passphrase` afterward, which may still be `NULL`.
- The callback is cleared after first invocation regardless of whether `set_passphrase` succeeded, so a transient callback failure cannot be retried automatically.
- Empty passphrases are rejected unconditionally, which is security-positive but can surprise callers that expected format-specific handling.

## Test/Build Signals
- Behavioral tests should cover explicit passphrase success, empty-string rejection, callback-based resolution, one-shot callback clearing, and allocation-failure propagation.
- The strict `ARCHIVE_STATE_NEW` checks are a strong signal for API-usage tests: calling setters after writing starts should fail.
- ZIP encryption code is the clearest integration signal because it depends on `__archive_write_get_passphrase` returning a stable string.
