# Research: sources/gcc/libatomic/config/posix/host-config.h

## Purpose
Defines the default POSIX protection hooks for libatomic by mapping generic protected critical sections onto per-address mutex-based lock helpers.

## Important APIs/Data Structures
- `libat_lock_1` and `libat_unlock_1` are declared as hidden helper functions.
- `protect_start` acquires the lock and returns dummy `0`.
- `protect_end` releases the lock.
- `protect_start_end` prevents another layer from redefining the same wrappers.

## Control Flow
If `protect_start_end` is not already defined by a more target-specific header, the file installs the wrappers and then continues with `#include_next <host-config.h>`. Runtime behavior is just lock acquire on entry and lock release on exit.

## Dependencies
- `config/posix/lock.c` for the lock implementation.
- Optional visibility support through `HAVE_ATTRIBUTE_VISIBILITY`.
- Generic fallback code that uses `protect_start`/`protect_end`.

## Integration Points
This is the common host-protection layer for POSIX-like targets. Generic C fallbacks in libatomic depend on it whenever no hardware atomic or word-sized CAS loop is available.

## Risks
The wrappers serialize only by hashed address, so unrelated objects can still contend on one mutex. Because the file is designed to be included after target-specific headers, include-order mistakes could replace a stronger platform-specific protection scheme with the generic mutex one.

## Test/Build Signals
POSIX builds should link only when the companion `lock.c` is present. Relevant runtime coverage includes fallback compare-exchange/load/store tests on overlapping and non-overlapping addresses to ensure the protection wrapper matches the intended locking granularity.
