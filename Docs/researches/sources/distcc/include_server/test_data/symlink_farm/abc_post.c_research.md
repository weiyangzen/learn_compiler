# Research: sources/distcc/include_server/test_data/symlink_farm/abc_post.c

## Purpose
Acts as the symlink-farm copy of the `abc_post.c` marker fixture used by computed-include tests. Its main role is to confirm that include resolution still lands on the post-variant file after the source tree is traversed through symlinks.

## Important APIs/Data Structures
- No functions, macros, or declarations are defined.
- The only content is a comment identifying the file as a dependency of `computed_includes.c`.

## Control Flow
There is no runtime control flow. During preprocessing, the file is selected when macro expansion in `computed_includes.c` yields `<abc_post.c>` and the resolver walks the symlink farm.

## Dependencies
Depends on `sources/distcc/include_server/test_data/symlink_farm/computed_includes.c` including it indirectly.
- The file itself is a symlink to `../abc_post.c`, so filesystem link handling is part of the dependency surface.

## Integration Points
Integrates with include-server parser tests that compare logical include names against physical filesystem targets.
- Complements `abc_pre.c`, `p1.h`, and the symlinked `computed_includes.c` in the same directory.

## Risks
Because the body is only a comment, tools that reason purely from token content may miss that the real test is path selection rather than semantics.
- Symlink normalization bugs can cause the test harness to treat this as the base fixture instead of a separate traversal case.

## Test/Build Signals
This is a pure test artifact rather than production code.
- Its presence under `symlink_farm` signals coverage of include resolution through symlinked directory layouts.
