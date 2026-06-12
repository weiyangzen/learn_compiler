# Research: sources/cmake/Utilities/cmexpat/lib/expat_external.h

## Purpose
This header defines the ABI boundary for Expat: calling conventions, import/export decoration, public character and size types, and the `XMLPARSEAPI` declaration macro used throughout `expat.h`. In the CMake vendored build it is tuned for static linking by force-defining `XML_STATIC`.

## Important APIs/data structures
- ABI macros:
  - `XMLCALL` for calling convention
  - `XMLIMPORT` for symbol visibility/import semantics
  - `XMLPARSEAPI(type)` for final function declarations
  - `XML_ATTR_MALLOC`, `XML_ATTR_ALLOC_SIZE(x)` for compiler attributes
- Build-mode decision:
  - `#define XML_STATIC` hard-codes static-library usage in this embedding.
- Public data types:
  - `XML_Char`
  - `XML_LChar`
  - `XML_Index`
  - `XML_Size`
- Unicode selection logic:
  - `XML_UNICODE`
  - `XML_UNICODE_WCHAR_T`
  - `XML_LARGE_SIZE`

## Control flow
- Entirely preprocessor-driven:
  - chooses `XMLCALL` by compiler/architecture
  - bypasses DLL import logic by defining `XML_STATIC`
  - optionally enables ELF visibility attributes if `XML_ENABLE_VISIBILITY` is non-zero
  - selects character and size typedefs based on `XML_UNICODE`, `XML_UNICODE_WCHAR_T`, and `XML_LARGE_SIZE`
  - enforces `sizeof(wchar_t) == 2` when `XML_UNICODE_WCHAR_T` is requested
- The output of that flow shapes every declaration in `expat.h`.

## Dependencies
- No includes beyond relying on compiler-provided keywords and possibly `wchar_t` visibility through the including environment.
- Consumed directly by `expat.h`.

## Integration points
- Every public Expat function declaration passes through `XMLPARSEAPI`.
- Static linking is an explicit integration choice here; downstream code should not expect shared-library import decorations in this vendored build.
- The type choices determine how parser text, error strings, byte indices, and sizes are represented across the library boundary.

## Risks
- Hard-coding `XML_STATIC` is correct for this local build but diverges from generic upstream packaging behavior.
- Calling convention mismatches can cause ABI breakage that compiles cleanly but crashes at runtime.
- Unicode configuration must be consistent across both library and consumer compilation units.
- `wchar_t` size enforcement can fail on platforms that do not meet the narrow UTF-16 expectation.

## Test/build signals
- Build signal: successful inclusion from `expat.h` across C and C++ compilers validates macro selection and typedefs.
- Link signal: static linking of `cmexpat` without import/export annotation issues confirms the `XML_STATIC` decision.
- ABI signal: callback invocation and public API calls working across compiler variants validate `XMLCALL`.
