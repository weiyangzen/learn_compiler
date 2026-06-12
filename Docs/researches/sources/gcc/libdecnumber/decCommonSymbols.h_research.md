# Research: sources/gcc/libdecnumber/decCommonSymbols.h

## Purpose
`decCommonSymbols.h` is a minimal integration header that conditionally remaps selected shared-symbol names when libdecnumber code is built inside libgcc. Its job is not numerical logic but symbol-namespace control, preventing collisions or enforcing runtime naming conventions for common lookup tables exported from `decCommon.c`.

## Important APIs/Data Structures
- The header exposes one include guard, `DECCOMMONSYMBOLS`, to make the remapping idempotent.
- Under `IN_LIBGCC2`, it remaps `DECCOMBFROM` to `__decCOMBFROM` and `DECCOMBMSD` to `__decCOMBMSD`.
- No functions or runtime data structures are defined here; the “API” is purely preprocessor-level symbol rewriting.

## Control Flow
- The entire file is one conditional-preprocessor sequence.
- First it prevents duplicate inclusion with `#if !defined(DECCOMMONSYMBOLS)`.
- Then, only when `IN_LIBGCC2` is defined, it replaces the public table identifiers with libgcc-prefixed names before the including source declares or references them.
- The header then closes both conditionals with no fallback logic, side effects, or runtime code.

## Dependencies
- It is included by `decCommon.c` before that file defines shared tables.
- The remapping assumes the surrounding build defines `IN_LIBGCC2` when compiling for the GCC runtime library environment.
- It depends entirely on the C preprocessor; there are no header inclusions or type dependencies of its own.

## Integration Points
- This header is the seam between generic libdecnumber sources and GCC runtime symbol policy.
- It specifically affects the visibility/naming of the combination-field lookup tables that other included code references by macro-expanded identifier.
- Because the mapping occurs at definition and use sites, every translation unit participating in these table declarations must include the header consistently.

## Risks
- The file is tiny, but a mismatch in `IN_LIBGCC2` usage across translation units can create unresolved symbols or duplicate symbol definitions at link time.
- Only two symbols are remapped. If additional shared tables later need namespacing and this header is not updated, the runtime integration can become inconsistent.
- Because the behavior is preprocessor-only, failures surface late as build/link issues rather than as type or syntax errors with rich diagnostics.

## Test/Build Signals
- The main signal is successful linkage in both normal and `IN_LIBGCC2` builds.
- A practical verification target is that objects built under libgcc export/reference `__decCOMBFROM` and `__decCOMBMSD`, while non-libgcc builds continue using the unprefixed names.
- The include guard itself is a build-safety signal, ensuring repeated inclusion does not produce macro churn.
