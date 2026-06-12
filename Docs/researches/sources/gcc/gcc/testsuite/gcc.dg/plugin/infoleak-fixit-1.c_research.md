# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/infoleak-fixit-1.c

## Purpose
This testcase focuses on diagnostic UX rather than just detection. It verifies that an analyzer infoleak warning for a partially initialized stack struct also offers a fix-it hint recommending zero-initialization at declaration.

## Important APIs/Data Structures
`struct st` contains a one-byte field followed by a `u32`, which creates both explicit and padding uninitialized regions when only `i` is assigned. `copy_to_user` is the sink from `test-uaccess.h`. The fix-it note references a `.0.` initializer, meaning whole-object initializer syntax rather than `memset`.

## Control Flow
`test` allocates `s`, writes only `s.i`, and copies the whole struct to userspace. The analyzer should warn that seven bytes are uninitialized and additionally emit a note suggesting a zero initializer at the declaration site.

## Dependencies
The file includes `string.h` and `test-uaccess.h`, though only the usercopy helper is semantically important. It depends on analyzer support and non-packed layout assumptions.

## Integration Points
This integrates with GCC’s diagnostic testsuite through `dg-message` expectations on both the stack-region note and the fix-it note. It complements the broader infoleak tests by locking down a user-facing remediation suggestion.

## Risks
The exact wording of the fix-it hint is part of the test contract, so even benign diagnostic rephrasing can break it. The byte-count and padding assumptions are also layout-dependent.

## Test/Build Signals
Compilation with `-fanalyzer` should emit one exposure warning, one note reporting seven uninitialized bytes, and one note suggesting zero-initialization at the declaration. No runtime execution occurs.

