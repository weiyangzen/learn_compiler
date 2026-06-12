# Research: sources/gcc/gcc/file-find.cc

## Purpose
`file-find.cc` implements small utility routines for building path-prefix lists and locating files relative to those prefixes. It is used by GCC driver helper programs that need to find companion tools or plugins without duplicating path search logic.

## Important APIs/Data Structures
- Static `debug` flag controlled by `find_file_set_debug`.
- `find_a_file`: searches an absolute name directly or a relative name under each `path_prefix` entry, honoring access mode and executable suffix rules.
- `do_add_prefix`: internal insertion helper that updates `max_len` and links a copied prefix string.
- `add_prefix` and `add_prefix_begin`: append or prepend search prefixes.
- `prefix_from_env` and `prefix_from_string`: split environment/path strings into normalized prefixes.

## Control Flow
`find_a_file` allocates a buffer sized from the maximum prefix length, requested file name, and optional host executable suffix. Absolute paths are tested directly, then with the suffix if configured. Relative names are concatenated to each prefix, rejected if they name a directory, and accepted only when `access` succeeds. If no match is found, the temporary buffer is freed and null is returned.

Prefix construction either appends or prepends `prefix_list` nodes. `prefix_from_env` reads an environment variable and delegates to `prefix_from_string`, which splits on `PATH_SEPARATOR`, turns empty entries into `./`, ensures directory separators are present, and records each prefix.

## Dependencies
- Includes `filenames.h` for path predicates, separators, and host filename portability.
- Uses system calls/library functions such as `access`, `stat`, `getenv`, `strcpy`, `strcat`, `strncpy`, and `free`.
- Uses GCC allocation helpers `XNEW`, `XNEWVEC`, and `xstrdup`.
- Depends on structures declared in `file-find.h`.

## Integration Points
- Used by `collect2.cc` to locate linker, `nm`, `ldd`, `strip`, `dsymutil`, and compiler helper tools.
- Used by `gcc-ar.cc` to locate the LTO plugin and tool personality executable.
- Debug logging can be enabled before searches to trace lookup decisions.

## Risks
- Returned strings from `find_a_file` are heap-allocated and must be freed by callers.
- Prefix nodes and duplicated prefix strings are not freed by this module, so prefix lists are expected to live for the process or be managed externally.
- `pprefix->max_len` must stay consistent with the list; callers should build lists only through the provided helpers.
- Path splitting treats empty path components as current directory, matching traditional PATH behavior but potentially surprising in security-sensitive contexts.
- `HOST_EXECUTABLE_SUFFIX` appending mutates the same buffer after a failed unsuffixed check; callers must pass names without assuming suffix handling elsewhere.

## Test/Build Signals
- Build signals include successful compilation on hosts with and without `HOST_EXECUTABLE_SUFFIX`.
- Functional tests should cover absolute paths, relative prefix searches, directory rejection, executable suffix probing, empty path components, and prepend-vs-append ordering.
- Debug output to stderr is a useful manual signal when path lookup fails.
