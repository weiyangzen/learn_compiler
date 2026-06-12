# Research: sources/gcc/gcc/config/xtensa/xtensa-passes.def

## Purpose
This pass-definition file inserts Xtensa-specific RTL passes into GCC’s pass pipeline. It schedules one large-constant legalization pass after postreload CSE and one synthesis/optimization pass before register renaming.

## Important APIs/data structures
- `INSERT_PASS_AFTER(pass_postreload_cse, 1, pass_xtensa_largeconst1)`.
- `INSERT_PASS_BEFORE(pass_regrename, 1, pass_xtensa_largeconst2)`.

## Control flow
There is no executable logic here; the file declaratively places pass constructors into the global pass pipeline. The actual pass implementations live in `xtensa.cc`.

## Dependencies
It depends on pass factory functions `make_pass_xtensa_largeconst1` and `make_pass_xtensa_largeconst2` being available through the target backend, and on the named core passes still existing at those scheduling points.

## Integration points
The file ties together GCC’s generic pass manager and Xtensa’s constant-materialization strategy. `largeconst1` runs after reload completion semantics matter, while `largeconst2` runs only in optimized non-debug builds.

## Risks
Pass-order assumptions are critical here. If upstream GCC changes the surrounding pass structure or the semantics of postreload/regrename phases, the inserted Xtensa passes may run too early or too late.

## Test/build signals
Pass-dump tests or `-fdump-passes` inspection can confirm placement. Functional tests around large constant generation are the best behavioral signal that the schedule is correct.
