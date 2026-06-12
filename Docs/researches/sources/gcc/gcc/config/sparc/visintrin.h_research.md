# Research: sources/gcc/gcc/config/sparc/visintrin.h

## Purpose
This header exposes SPARC VIS intrinsics to C/C++ code as always-inline wrappers around GCC builtins. It provides a stable programmer-facing interface for vector, compare, edge-mask, alignment, arithmetic, and graphics/status-register operations across VIS generations.

## Important APIs/Data Structures
- Availability is gated by `#ifdef __VIS__`, so the header only becomes active when the compiler target advertises VIS support.
- It defines vector and scalar helper types: `__v2si`, `__v1si`, `__v4hi`, `__v2hi`, `__v8qi`, `__v4qi`, and `__i64`.
- The API surface is versioned:
  - Base VIS wrappers include alignment and packed-arithmetic helpers such as `__vis_alignaddr`, `__vis_faligndatav8qi`, `__vis_fpack16`, `__vis_fpmerge`, `__vis_pdist`, and compare/edge helpers.
  - `__VIS__ >= 0x200` adds GSR access and additional edge/array/shuffle operations such as `__vis_write_gsr`, `__vis_read_gsr`, `__vis_bmask`, and `__vis_bshufflev*`.
  - `__VIS__ >= 0x300` adds a larger set of arithmetic, compare, multiply, pack, checksum, and half-add/subtract operations.
  - `__VIS__ >= 0x400` adds further packed min/max, compare, and averaging-style vector operations.
- Every exported function is `extern __inline` with `__gnu_inline__`, `__always_inline__`, and `__artificial__`, minimizing wrapper overhead and improving debug presentation.

## Control Flow
The header has almost no logic beyond preprocessor gating. Inclusion checks `_VISINTRIN_H_INCLUDED`, then `__VIS__`, then finer-grained version thresholds. Each intrinsic wrapper simply forwards its arguments to a matching `__builtin_vis_*` builtin and returns the result. No additional validation, fallback lowering, or state management is present in the wrapper layer.

## Dependencies
- Depends on the compiler defining `__VIS__` and supporting the corresponding `__builtin_vis_*` builtins.
- Relies on GCC vector-size and mode attributes for type declarations.
- For `__VIS__ >= 0x200`, it depends on builtins that access the graphics status register (`gsr`).

## Integration Points
- This header is the bridge between user source code and backend builtin expansion for VIS instructions.
- The intrinsic names are intentionally thin wrappers, so backend support for the builtins is the real execution path; this header mainly standardizes types and naming.
- Its preprocessor gates let the same source compile differently depending on the selected SPARC VIS level.

## Risks
- The wrapper layer assumes builtin availability matches the advertised `__VIS__` level. If those drift, users will see compile failures in seemingly valid code.
- Type correctness matters: the vector-size typedefs define the ABI surface for these intrinsics, so accidental changes would break overload expectations and code generation.
- Because everything is force-inlined, debugability and diagnostics depend heavily on builtin behavior rather than on this header.

## Test/Build Signals
- Successful compilation of VIS intrinsic users at each `__VIS__` level is the primary signal.
- Backend tests should verify that wrappers lower directly to the intended VIS instructions rather than to generic scalar code.
- Negative tests are also useful: compiling code that uses higher-version intrinsics with a lower `__VIS__` level should fail at preprocessing/name-resolution time.
