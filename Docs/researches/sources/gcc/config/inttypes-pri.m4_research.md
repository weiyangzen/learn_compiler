# Research: sources/gcc/config/inttypes-pri.m4

## Purpose
`inttypes-pri.m4` checks whether the `PRIxNN` and related format macros from `<inttypes.h>` are broken, allowing downstream code to compensate for nonconforming C libraries.

## Important APIs/Data Structures
Its only macro, `gt_INTTYPES_PRI`, requires `gt_HEADER_INTTYPES_H`, caches `gt_cv_inttypes_pri_broken`, and defines `PRI_MACROS_BROKEN` when a compile test shows the macros are unusable.

## Control Flow
If `<inttypes.h>` exists according to `gt_HEADER_INTTYPES_H`, the macro compiles a test that references `PRId8`-style macros. A failed compile marks the macros broken and triggers the preprocessor define.

## Dependencies
This probe depends on the earlier inttypes header check and on the compiler/preprocessor understanding the C99 format macros well enough to reject malformed headers.

## Integration Points
Code that prints fixed-width integer types can branch on `PRI_MACROS_BROKEN` to avoid direct use of broken standard macros.

## Risks
The test is compile-only and may miss subtler runtime formatting defects. It also only runs when `<inttypes.h>` is found, so alternate header arrangements are outside its scope.

## Test/Build Signals
Configure prints whether the `inttypes.h` PRI macros are broken. A defined `PRI_MACROS_BROKEN` indicates portability shims should be active.
