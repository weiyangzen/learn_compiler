# Research: sources/gcc/gcc/m2/gm2-libs-ch/xlibc.c

## Purpose
Re-exposes selected libc helpers such as `strdup` where the normal symbol is poisoned or unavailable in the build environment.

## Important APIs/Data Structures
- Exported functions: xstrdup
- Direct includes: config.h, system.h, ansidecl.h

## Control Flow
The implementation allocates a destination buffer, copies the source string, and returns the duplicate pointer or `NULL` on allocation failure. There is no extra ownership machinery.

## Dependencies
Direct textual dependencies come from: config.h, system.h, ansidecl.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
Ownership is transferred to the caller, and there is no length guarding beyond `strlen`/`strcpy`, so the function assumes a valid NUL-terminated source pointer.

## Test/Build Signals
Build confidence mainly comes from successful compilation on the target host and from runtime/library integration tests that exercise the wrapped host API. The file itself does not embed self-tests.
