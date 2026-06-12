# Research: sources/ccache/src/ccache/util/umaskscope.hpp
## Purpose
`UmaskScope` is a small RAII helper for temporarily changing the process-global umask and restoring the previous value when the scope ends.

## Important APIs/Data Structures
It stores `std::optional<mode_t> m_saved_umask` and exposes a constructor taking an optional new mask plus `release()` for early restoration.

## Control Flow
Destruction calls `release()`. The optional constructor argument signals that callers can choose between “no change” and “set a new mask now” without branching outside the class.

## Dependencies
It depends on `<sys/types.h>` and `<optional>`.

## Integration Points
This utility complements `process.cpp`’s umask helpers and is appropriate anywhere ccache needs scoped file creation permissions.

## Risks
Umask is process-global, so scoped changes are only safe when callers understand concurrent file creation effects across threads.

## Test/Build Signals
Meaningful behavior is implemented in `umaskscope.cpp`; builds should validate both Windows no-op and POSIX restore behavior.
