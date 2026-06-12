# Research: sources/automake/PLANS/subdir-objects.txt

## Purpose
This plan documents the migration path toward making `subdir-objects` behavior the default and eventually the only object-placement mode in Automake 2.0.

## Important APIs/data structures
- The central interface is the `subdir-objects` option and its effect on where object files are emitted.
- Milestones are encoded by release buckets: 1.13.2 fixes, 1.14 warnings, pre-2.0 cleanup work, and 2.0 semantics.

## Control flow
The note starts from the historical default of flattening object outputs into the current directory, argues that subdirectory-local object placement is the natural model, then lays out the staged rollout: fix correctness bugs, warn when users omit the option, finish remaining bug work, and finally make the option a no-op compatibility alias once the new behavior is mandatory.

## Dependencies
- Depends on Automake code generation for compilation rules and warning emission.
- References test coverage such as `t/ccnoco4.sh` and outstanding bug work.

## Integration points
This plan affects generated make rule semantics, user-visible warnings, and the testsuite. It also impacts APIs or assumptions in downstream packages that look for objects in top-level build directories.

## Risks
- Changing the default object layout can break out-of-tree scripts, hand-written rules, or packaging logic that assume flattened object paths.
- The note highlights compiler-flag edge cases around `-c -o`, so code generation changes must be cross-compiler safe.

## Test/build signals
- Mentioned signals include the bug-fix test `t/ccnoco4.sh`, warning suppression when all sources are already top-level, and successful builds under the new object placement semantics.
