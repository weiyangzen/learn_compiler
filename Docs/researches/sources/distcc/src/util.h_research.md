# Research: sources/distcc/src/util.h

## Purpose
Declares the shared utility surface that many distcc modules use for strings, paths, environment handling, system metrics, tokenization, and portability wrappers.

## Important APIs/data structures
- Process/system APIs: `dcc_exit()`, `dcc_timecmp()`, `dcc_getcurrentload()`, `dcc_getloadavg()`, `dcc_get_proc_stats()`, `dcc_get_disk_io_stats()`.
- String/path helpers: `str_startswith()`, `str_equal`, `dcc_abspath()`, `dcc_trim_path()`, `dcc_set_path()`, `dcc_dup_part()`.
- I/O and signal helpers: `dcc_redirect_fd()`, `set_cloexec_flag()`, `dcc_ignore_sigpipe()`, `dcc_remove_if_exists()`.
- Lookup/tokenization helpers: `dcc_which()`, `dcc_tokenize_string()`.
- Compatibility declarations for `strlcpy()` and `getline()` when needed.

## Control flow
There is no runtime flow here. The header aggregates declarations from `util.c` and gates some prototypes behind configure-time `HAVE_*` macros.

## Dependencies
Requires common C headers and wider project macros such as `NORETURN`.

## Integration points
Included by a large fraction of the distcc source tree, making it one of the primary internal utility headers.

## Risks
Because this header is broad, signature changes have a large blast radius. Some declarations expose platform-specific semantics, like `/proc`-derived stats and socket detection.

## Test/build signals
Compile success across the tree is the key signal. Any drift between these declarations and `util.c` would be caught quickly by normal builds.
