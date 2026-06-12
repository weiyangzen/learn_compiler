# Research: sources/gcc/gcc/config/i386/avx512erintrin.h

## Purpose
This file no longer provides intrinsics. Its sole purpose is to hard-fail compilation with a statement that AVX-512ER support has been removed since GCC 15. In practical terms, it serves as a tombstone header that prevents any continued use of the previous AVX-512ER intrinsic interface.

## Important APIs/Data Structures
- There are no APIs, typedefs, inline wrappers, macros, or data structures in the file.
- The only substantive construct is:
  - `#error "AVX512ER support has been removed since GCC 15."`

## Control Flow
- Preprocessing immediately hits `#error`, so there is no conditional logic, feature gating, wrapper dispatch, or cleanup path.
- Because the file terminates translation during preprocessing, none of the usual intrinsic-header patterns appear here: no `<immintrin.h>` guard, no `#pragma GCC target`, no inline wrappers, and no macro fallbacks.

## Dependencies
- The file has no code-level dependencies beyond the C preprocessor itself.
- Its message establishes a policy dependency on GCC versioned support decisions: AVX-512ER is intentionally unavailable in this compiler lineage.

## Integration Points
- Integrates negatively rather than positively: any code path that still tries to include or use this header will fail to build.
- Serves as a migration signal to the surrounding x86 intrinsic stack and downstream codebases that AVX-512ER-specific call sites must be removed, replaced, or conditionally excluded elsewhere.

## Risks
- Any stale source that still references AVX-512ER intrinsics will now fail at preprocessing time, so upgrade breakage is the primary risk.
- Because the file contains no compatibility shim or deprecation layer, there is no gradual migration path inside the header itself.
- The absence of guards or explanatory alternatives means downstream maintainers must locate replacement implementations outside this file.

## Test/Build Signals
- The build signal is explicit and unconditional: inclusion fails with the exact error text stating removal since GCC 15.
- There are no runtime semantics to test; validation here is limited to ensuring build systems and conditional compilation no longer attempt to consume AVX-512ER intrinsics through this header.
