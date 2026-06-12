# Research: sources/distcc/include_server/test_data/abc_pre.c

## Purpose
Acts as the `#ifdef C` branch target for the computed-include fixture in `computed_includes.c`.

## Important APIs/Data Structures
The content is only a marker comment, so the filename itself is the effective test datum.

## Control Flow
It would be chosen when `computed_includes.c` expands `m(abc)` to `<abc_pre.c>` because macro `C` is defined.

## Dependencies
Relies on the same include-search behavior as `abc_post.c`, but for the alternate conditional branch.

## Integration Points
Forms a branch pair with `abc_post.c` so test code can distinguish preprocessor state through resolved include paths.

## Risks
The file does not force semantic compilation behavior, so weak tests could pass even if the wrong branch is resolved, provided any file with the expected name exists.

## Test/Build Signals
The “Used by `computed_includes.c`” comment identifies it as targeted fixture input rather than reusable source.
