# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_cmdline_private.h

## Purpose
`archive_cmdline_private.h` defines the internal argv/path container and declares the private parser/allocation/free APIs implemented in `archive_cmdline.c`.

## Important APIs/Data Structures
- `struct archive_cmdline` with:
  `path` for the executable path,
  `argv` for a NULL-terminated argument vector,
  `argc` for count excluding the terminator.
- Declared functions:
  `__archive_cmdline_allocate()`,
  `__archive_cmdline_parse()`,
  `__archive_cmdline_free()`.

## Control Flow
The API implies a straightforward lifecycle: allocate -> parse one command string into `path`/`argv` -> consume by a launcher -> free. The shape of `argv` being NULL-terminated matches typical `exec`-style integration.

## Dependencies
- No heavy includes; it is a narrow declaration header.
- Guarded for internal build use, but explicitly also usable from tests via `__LIBARCHIVE_TEST`.

## Integration Points
- `archive_cmdline.c` is the implementation.
- Any internal module that wants a parsed external-command representation should depend on this header instead of rolling its own parser state.

## Risks
- The structure is fully exposed, so callers can mutate fields directly and violate ownership assumptions if they bypass the helper functions.
- Cross-platform path semantics are not encoded here; the representation is generic and leaves launcher-specific normalization to callers.

## Test/Build Signals
- The `__LIBARCHIVE_TEST` exception is the strongest signal that this helper is expected to be exercised directly by internal tests.
