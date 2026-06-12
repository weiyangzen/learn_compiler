# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-34.c

## Purpose
- Instantiates `builtin-arith-overflow-1.h` for signed `_BitInt(575)`.
- Pushes the common overflow builtin coverage to a very large width used by the wide torture cases.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-1.h`
- `TESTS(_BitInt(575), (-61832600368276133515125630254911797508782837275302959978515764023224306276632966792579100265310761247399417856504034834837841258576687802491886538775473291979151693037174783wb - 1), 61832600368276133515125630254911797508782837275302959978515764023224306276632966792579100265310761247399417856504034834837841258576687802491886538775473291979151693037174783wb)`
- Macro-generated test functions form the actual runtime work.

## Control Flow
- The include creates concrete tests when 575-bit support is present.
- `main` re-expands `TESTS(...)` to call those generated functions.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 575`
- GNU C23 mode
- Shared overflow harness header

## Integration Points
- Connects the common overflow regression suite to the largest width used in this work item.
- Important for backends that lower 575-bit arithmetic through multiword helper routines.

## Risks
- Extreme-width constants stress parser, folder, and backend range handling simultaneously.
- Any mismatch between template assumptions and 575-bit helper-call lowering is likely to surface here.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Uses `-std=gnu23`.
- Expensive optimization and LTO runs may be skipped.
