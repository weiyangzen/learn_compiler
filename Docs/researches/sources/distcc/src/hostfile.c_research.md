# Research: sources/distcc/src/hostfile.c

## Purpose
- Loads a host specification file from disk and feeds its contents into the core host parser.

## Important APIs/Data Structures
- Exports `dcc_parse_hosts_file(const char *fname, struct dcc_hostdef **ret_list, int *ret_nhosts)`.
- Works with `struct dcc_hostdef` from `hosts.h`.
- Delegates file IO to `dcc_load_file_string` and syntax parsing to `dcc_parse_hosts`.

## Control Flow
- Logs the target filename, reads the whole file into memory, parses the host specification string, then frees the buffer.
- Errors from load or parse propagate directly to the caller.

## Dependencies
- Directly depends on `hosts.h`, `exitcode.h`, and the listed `loadfile.c` helper.
- Uses tracing and utility routines for logging and memory cleanup.

## Integration Points
- Serves as the file-backed branch of host discovery used by `dcc_get_hostlist`.
- Keeps parsing policy centralized in `hosts.c` rather than duplicating grammar logic.

## Risks
- Whole-file loading is simple but scales poorly for unexpectedly large host files.
- Parsing inherits all grammar ambiguity and validation limits from `hosts.c`.

## Test/Build Signals
- Thin adapter layer; its main value is integration coverage between file loading and host parsing.
- Good candidate for fixture-based tests with representative host files.
