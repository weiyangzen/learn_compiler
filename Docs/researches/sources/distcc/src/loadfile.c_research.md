# Research: sources/distcc/src/loadfile.c

## Purpose
- Loads an entire file into a NUL-terminated heap buffer for later parsing.

## Important APIs/Data Structures
- Exports `dcc_load_file_string`.
- Uses `struct stat` to size the read buffer and a plain `char *` output.

## Control Flow
- Opens the file, stats it, allocates `size + 1` bytes, reads the file body, appends a terminating NUL, closes the fd, and returns the buffer.
- Errors at any stage log a warning/error, free intermediate resources, and return a distcc exit code.

## Dependencies
- Depends on `exitcode.h`, `io.c`’s `dcc_close`, and tracing/util helpers.
- Uses standard POSIX file IO and allocation primitives.

## Integration Points
- Used by `hostfile.c` to feed host parser input from disk.
- More generally provides an adapter from file-backed configuration to string-based parsers.

## Risks
- Whole-file reads are simple but not streaming-friendly.
- The caller is responsible for freeing the returned string, and large files can drive memory spikes.
- Partial read handling must remain exact to avoid silent truncation.

## Test/Build Signals
- Straightforward module suitable for fixture-based tests around empty files, short reads, and permission failures.
- Small footprint but foundational for any configuration path that starts from a file.
