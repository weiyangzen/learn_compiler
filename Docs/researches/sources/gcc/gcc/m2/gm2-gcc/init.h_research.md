# Research: sources/gcc/gcc/m2/gm2-gcc/init.h

## Purpose
`init.h` is the C/C++ header for the GM2 initialization bridge. It gives non-Modula-2 callers access to the two startup functions implemented in `init.cc`.

## Important APIs/Data Structures
- Function declarations: `init_FrontEndInit(void)` and `init_PerCompilationInit(const char *filename)`.
- Conditional `extern "C"` block under `init_cpp`.

## Control Flow
No local behavior. The header exposes the same two-phase lifecycle as the implementation: one-time frontend init followed by per-compilation initialization.

## Dependencies
- Self-contained aside from standard C/C++ compilation context.
- Depends on `init.cc` providing the two exported symbols.

## Integration Points
- Used by GCC-side or driver-side C/C++ code that needs to start the GM2 frontend.
- The optional C linkage wrapper keeps the ABI stable when included from C++.

## Risks
- The `init_cpp` macro convention is custom; misuse could produce wrong linkage decorations.
- The header does not document call ordering or ownership of the filename string.

## Test/Build Signals
- Primary signal is successful link compatibility with `init.cc`.
- Header consumers rely on ABI stability rather than any logic in the file itself.
