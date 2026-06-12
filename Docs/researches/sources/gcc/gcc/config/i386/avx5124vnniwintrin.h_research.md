# Research: sources/gcc/gcc/config/i386/avx5124vnniwintrin.h

## Purpose
This header acts as a hard removal stub for AVX5124VNNIW intrinsics. Instead of exporting wrappers, it exists to stop compilation and state that GCC removed support beginning with GCC 15.

## Important APIs/Data Structures
The file defines no user-callable intrinsics and no vector or mask types. Its only substantive construct is:
- `#error "AVX5124VNNIW support has been removed since GCC 15."`

## Control Flow
There is no runtime path and no inline-wrapper lowering logic. The entire file is a preprocessor abort path, so inclusion terminates compilation immediately.

## Dependencies
- Only the C preprocessor is involved.
- The file does not rely on the usual x86 intrinsic infrastructure because it intentionally exports nothing.

## Integration Points
Within GCC’s intrinsic include tree, this file functions as a compatibility boundary. Any toolchain consumer still expecting AVX5124VNNIW headers will discover the feature removal here rather than through missing symbols later in compilation.

## Risks
- Existing codebases may treat this as a surprising hard failure if they do not gate inclusion by compiler version.
- Build systems that merely check for header presence rather than compiling a probe can mis-detect support, because the file exists but is unusable by design.

## Test/Build Signals
- The build signal is direct and strong: inclusion must fail with the named removal diagnostic.
- The most relevant validation is a compile-fail test that checks the diagnostic text and confirms GCC does not accidentally retain a partial or stale intrinsic API.
