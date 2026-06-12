# Research: sources/distcc/include_server/test_data/symlink_farm/test_directory_probing.c

## Purpose
Exercises directory probing in a symlinked fixture tree. It checks that header search prefers the real file `dfoo/i_am_perhaps_a_directory.h` over a same-named directory encountered in the nearby filesystem.

## Important APIs/Data Structures
- Contains a single quoted include of `"i_am_perhaps_a_directory.h"`.
- The surrounding comments document the intended ambiguity between a directory and a header filename.

## Control Flow
There is no runtime flow. Preprocessing triggers a header lookup where the resolver must ignore the directory `test_data/i_am_perhaps_a_directory.h` and continue until it finds the file inside linked `dfoo`.

## Dependencies
Depends on the directory named `sources/distcc/include_server/test_data/i_am_perhaps_a_directory.h`.
- Depends on the actual file `sources/distcc/include_server/test_data/dfoo/i_am_perhaps_a_directory.h` reached through the symlinked search layout.

## Integration Points
Combines directory probing rules with symlink traversal.
- It is the symlink-farm analogue of `test_data/test_directory_probing.c`.

## Risks
Resolvers that treat a matching path prefix as success may stop on the directory and never continue to the real header.
- Symlink canonicalization can further complicate diagnostics because the source path and resolved target path differ.

## Test/Build Signals
Purpose-built lookup regression fixture.
- The name and comments make it a direct signal for header-vs-directory ambiguity handling in include search code.
