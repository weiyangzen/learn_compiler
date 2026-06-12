# Research: sources/gcc/gcc/ada/adadecode.h

## Purpose

`adadecode.h` publishes the C interface for GNAT Ada-name decoding helpers so C and C++ clients can request decoded Ada entity names or raw encoding suffixes.

## Important APIs/data structures

- `extern void __gnat_decode (const char *, char *, int);`
- `extern void get_encoding (const char *, char *);`
- C++ compatibility wrapper with `extern "C"`.

There are no structs or enums in this header; it is purely an interface declaration file.

## Control flow

The header contains no executable control flow. Its functional contract is carried in comments:

- `__gnat_decode` expects an encoded name, an output buffer, and a verbosity flag.
- `get_encoding` returns a colon-separated list of GNAT encoding suffixes extracted from an encoded name.

## Dependencies

- No direct header includes are required in this file.
- It assumes consumers understand the buffer-sizing contract documented in comments for `__gnat_decode`.
- The implementation lives in `adadecode.c`.

## Integration points

- Used by runtime/library clients that link against `adadecode.o`.
- The `extern "C"` guards make it safe to include from mixed C/C++ components in the GCC/GNAT toolchain.
- Comments tie the API semantics to Ada-side mangling rules in `exp_dbug.ads`.

## Risks

- The interface uses raw pointers and caller-managed buffers, so misuse is easy if callers ignore the sizing guidance.
- `get_encoding` has a generic name and is not namespaced with a `__gnat_` prefix, which increases the chance of symbol-name collisions in large mixed-language builds.
- The header documents behavior but does not expose any status/error return mechanism.

## Test/build signals

- Build signal is simple linkage: successful compilation of users requires the corresponding implementation object to be present.
- The documented safe buffer size formula is the main usage-time validation hint.
- No compile-time feature macros or test hooks are defined here.
