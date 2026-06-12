# Research: sources/gcc/gcc/config/i386/avx5124fmapsintrin.h

## Purpose
This header no longer provides intrinsics. Its only functional purpose is to make any attempt to use the legacy AVX5124FMAPS interface fail at preprocessing time with a clear removal message.

## Important APIs/Data Structures
There are no APIs, typedefs, masks, or vector data structures defined here. The only operative construct is:
- `#error "AVX5124FMAPS support has been removed since GCC 15."`

## Control Flow
There is no runtime or inline-wrapper logic. Compilation stops immediately when the file is parsed. That makes the control flow effectively a single preprocessing failure path.

## Dependencies
- The file depends only on the preprocessor.
- It no longer depends on `<immintrin.h>`, x86 vector types, or backend builtins because no intrinsic surface remains.

## Integration Points
The integration point is negative rather than additive: any legacy include chain that still references this header will now receive an explicit compatibility break. That makes the file a migration marker inside GCC’s intrinsic tree, signaling that downstream code must stop expecting AVX5124FMAPS support from GCC 15 onward.

## Risks
- Downstream projects with stale include lists or feature probes may fail unexpectedly if they still reference this header.
- Because the file contains only an error, there is no compatibility shim or deprecation period inside the header itself; migration has to happen outside this file.

## Test/Build Signals
- The primary build signal is the explicit preprocessor error message naming GCC 15 as the removal point.
- A meaningful test would be a compile-fail coverage check asserting that inclusion emits the expected diagnostic rather than silently succeeding or producing a different error.
