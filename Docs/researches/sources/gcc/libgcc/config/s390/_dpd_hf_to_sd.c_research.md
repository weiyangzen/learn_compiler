# Research: sources/gcc/libgcc/config/s390/_dpd_hf_to_sd.c

## Purpose
Provides a tiny decimal-floating conversion shim for S/390. Each file forces GCC to materialize a specific decimal to/from half/single/double/tfmode conversion as a standalone libgcc helper.

## Important APIs/Data Structures
- Functions: force_bfp_extend, __dpd_extendhfsd.
- Types/data structures: float.

## Control Flow
Entry logic is centered on `force_bfp_extend`. Additional helpers in the same file include __dpd_extendhfsd.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Exposes libgcc/runtime entrypoints such as force_bfp_extend, __dpd_extendhfsd for compiler-emitted calls or runtime startup hooks.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
