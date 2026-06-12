# Research: sources/distcc/include_server/test_data/symlink_farm/abc_pre.c

## Purpose
Provides the symlink-farm version of the alternate computed-include target selected when macro `C` is defined. It exists to verify that the include server can distinguish the pre/post branches even when the fixture tree is entered through symlinks.

## Important APIs/Data Structures
- No executable APIs or declarations.
- The file is only a labeled marker comment, mirroring `../abc_pre.c`.

## Control Flow
There is no local control flow. The effective flow is in the preprocessor of `computed_includes.c`, where `m(abc)` expands to `<abc_pre.c>` when `C` is defined.

## Dependencies
Depends on the macro path in `sources/distcc/include_server/test_data/symlink_farm/computed_includes.c`.
- Depends on symlink resolution because this fixture is a link to `../abc_pre.c`.

## Integration Points
Used together with the symlink-farm `computed_includes.c`, `abc_post.c`, and `p1.h` to exercise identical token content under a different filesystem topology.

## Risks
The file has no compile-time signal beyond being selected, so failures can look identical to missing-include or wrong-branch bugs.
- Reports or tooling that deduplicate symlinked files may obscure that this path is intentionally distinct from the base fixture.

## Test/Build Signals
Strong test-only signal: it is a tiny symlinked marker file under `test_data/symlink_farm`.
- It helps validate macro-driven include resolution under alternate path canonicalization conditions.
