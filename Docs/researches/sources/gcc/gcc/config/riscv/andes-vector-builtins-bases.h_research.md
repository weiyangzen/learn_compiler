# Research: sources/gcc/gcc/config/riscv/andes-vector-builtins-bases.h

## Purpose
Declares the Andes RVV builtin `function_base` instances that the RISC-V vector builtin framework uses to attach names to expansion behavior.

## Important APIs/data structures
- `namespace riscv_vector::bases`.
- Extern declarations for `nds_vfwcvt_s`, `nds_vfncvt_bf16`, `nds_vln8`, `nds_vfpmadt`, `nds_vd4dots`, and related variants.

## Control flow
There is no runtime logic. The header gives other compilation units stable symbols for the singleton `function_base` objects defined in `andes-vector-builtins-bases.cc`.

## Dependencies
Depends on prior declaration of `function_base` from the RISC-V vector builtin framework. It is effectively part of an X-macro-like registration pipeline with the Andes builtin definition tables.

## Integration points
Included where Andes vector intrinsic tables need to bind user-facing builtin names to concrete expansion objects.

## Risks
The main risk is declaration drift: missing or renamed externs will break registration at compile time, while semantic mismatches are deferred to the implementation file.

## Test/build signals
This header is validated indirectly by successful compilation of Andes RVV builtin registration code. Failures surface as unresolved names or type mismatches during build.
