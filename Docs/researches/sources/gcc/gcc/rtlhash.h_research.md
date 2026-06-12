# Research: sources/gcc/gcc/rtlhash.h

## Purpose
`rtlhash.h` is the minimal declaration header for GCC RTL hashing. It exposes the single helper used to add an `rtx` tree into an `inchash` accumulator.

## Important APIs/Data Structures
- Namespace `inchash` hosts `extern void add_rtx(const_rtx, hash &);`.
- The interface couples GCC's `const_rtx` tree type with the generic `inchash::hash` state object.

## Control Flow
- There is no executable logic in the header; it is purely a declaration wrapper with include guards.

## Dependencies
- Requires includers to have `const_rtx` and `hash` visible, typically by including `rtl.h` and the relevant inchash definitions first or transitively.
- The implementation lives in `rtlhash.cc`.

## Integration Points
- Backend code that already maintains an `inchash::hash` can include this header and feed RTL nodes without needing deeper knowledge of `rtlhash.cc`.
- The narrow interface keeps hashing opt-in and decoupled from other RTL analysis utilities.

## Risks
- Because the header does not include the types it names, include-order mistakes can produce build failures if a user includes `rtlhash.h` too early.
- The interface says nothing about semantic strength or collision expectations, so callers must know from convention that this is structural hashing rather than full equality.

## Test/Build Signals
- Build verification is straightforward: any mismatch between declaration and implementation will fail at compile or link time.
- The tiny API surface suggests most behavioral coverage comes indirectly from whichever caches or hash tables use `add_rtx`.
