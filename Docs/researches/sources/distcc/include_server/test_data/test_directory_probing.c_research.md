# Research: sources/distcc/include_server/test_data/test_directory_probing.c

## Purpose
Targets header search behavior when a pathname component matches both a directory and a possible header filename. The fixture verifies that the include server keeps probing until it finds the actual file in `dfoo`.

## Important APIs/Data Structures
- Single quoted include of `"i_am_perhaps_a_directory.h"`.
- Comments describe the expected search behavior and why the current directory should not satisfy the include.

## Control Flow
Preprocessing triggers a quoted-include lookup. The resolver should skip the directory named `i_am_perhaps_a_directory.h` in `test_data` and continue searching include directories until it reaches the real file under `dfoo`.

## Dependencies
Depends on the directory `sources/distcc/include_server/test_data/i_am_perhaps_a_directory.h`.
- Depends on the actual header file `sources/distcc/include_server/test_data/dfoo/i_am_perhaps_a_directory.h`.

## Integration Points
Exercises the include server’s stat/probing logic rather than token parsing.
- Closely related to `stat_triggers` fixtures and to the symlink-farm version of this same test.

## Risks
Directory entries can produce false positives if the implementation checks existence but not file type.
- Overaggressive caching of failed probes may poison later searches if the wrong path is memoized as definitive.

## Test/Build Signals
Good regression case for directory-vs-file ambiguity in include search.
- The fixture is intentionally minimal so that any failure localizes to probing logic rather than syntax or runtime behavior.
