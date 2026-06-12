# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_options_private.h

## Purpose
Declares the internal option-parsing callback contract and helper entry points shared by libarchive modules.

## Important APIs/data structures
- `typedef int (*option_handler)(struct archive *a, const char *mod, const char *opt, const char *val);`
- Prototypes for `_archive_set_option`, `_archive_set_options`, and `_archive_set_either_option`.
- Includes `archive_platform.h` and `archive_private.h` so option helpers can use internal archive state and error APIs.

## Control flow
This header does not implement logic itself. It exposes the function signatures that allow concrete readers, writers, formats, and filters to register option handlers and funnel public option strings into the shared parser in `archive_options.c`.

## Dependencies
- Internal archive core types from `archive_private.h`.
- Platform configuration from `archive_platform.h`.

## Integration points
Any libarchive subsystem that supports `archive_*_set_option(s)` style configuration can depend on this header. It centralizes the handler signature so format and filter modules speak the same protocol as the parser.

## Risks
The semantics of handler return codes are only implicit here and must stay aligned with `archive_options.c`; changing them in one place would silently break all option consumers. Because this is a private header, accidental external use would tie callers to unstable internal APIs.

## Test/build signals
Build success requires all option-consuming modules to match this callback signature. Indirect tests come from the option APIs implemented elsewhere; if those pass across formats and filters, this contract is probably still sound.

