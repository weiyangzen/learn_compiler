# Research: sources/dtc/util.c

## Purpose
This file provides the shared utility layer for dtc/libfdt command-line programs: safe allocation wrappers, path/string helpers, escape decoding, file I/O for DT blobs, property-type decoding, pretty-printing of property data, and standardized version/usage output.

## Important APIs/data structures
- String/path helpers: `xstrdup`, `xstrndup`, `xasprintf`, `xasprintf_append`, `join_path`, `fprint_path_escaped`.
- Parsing helpers: `get_escape_char`, `utilfdt_decode_type`.
- I/O helpers: `utilfdt_read_err`, `utilfdt_read`, `utilfdt_write_err`, `utilfdt_write`.
- Presentation helpers: `util_is_printable_string`, `utilfdt_print_data`, `util_version`, `util_usage`.

## Control flow
- File readers/writers use simple open/read/write loops and propagate `errno`-style failures.
- `get_escape_char()` dispatches escape sequences to octal, hex, or fixed-character decoders.
- `utilfdt_decode_type()` parses an optional width qualifier followed by a required type code and rejects any leftover characters.
- `utilfdt_print_data()` chooses string, cell-array, or byte-array formatting based on data shape.

## Dependencies
- Depends on libfdt for `fdt_totalsize`, `fdt32_to_cpu`, and shared DT integer types.
- Depends on `version_gen.h` for `DTC_VERSION`.
- Uses POSIX file APIs and standard C varargs/stdio helpers.

## Integration points
- This is the common plumbing layer behind dtc utility frontends and their tests.
- `utilfdt_decode_type()` is directly exercised by `utilfdt_test.c`.
- `utilfdt_print_data()` defines the human-readable property format many tools share.

## Risks
- `utilfdt_read_err()` stores `bufsize` rather than actual bytes read in `len`, which callers must interpret carefully.
- `die()`-based allocators and some parsing errors terminate the process rather than returning recoverable status.
- Escape parsing assumes trusted string bounds from the caller.

## Test/build signals
- The mix of CLI formatting and low-level file routines shows this file is meant to be reused broadly across small utilities.
- The dedicated unit test for `utilfdt_decode_type()` confirms this interface is a stable shared contract.
