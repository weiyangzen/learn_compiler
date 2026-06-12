# Research: sources/gcc/gcc/config/riscv/sifive-vector-builtins-bases.h

## Purpose
This header declares the `function_base` entry points for SiFive custom vector builtins. It is the declaration-side companion to `sifive-vector-builtins-bases.cc`.

## Important APIs/Data Structures
- Namespace `riscv_vector`.
- Constant `CP_USE_COPROCESSORS = 1U << 6`, used to tag builtin call properties for coprocessor-using operations.
- `namespace bases` declarations for `sf_vqmacc`, `sf_vqmaccu`, `sf_vqmaccsu`, `sf_vqmaccus`, `sf_vfnrclip_x_f_qf`, `sf_vfnrclip_xu_f_qf`, and `sf_vc`.
- Each declaration is `extern const function_base *const`, matching the vector builtin framework's registry pattern.

## Control Flow
- There is no runtime logic here; the header only exposes symbols for later registration and lookup.

## Dependencies
- Assumes `function_base` is already declared by the generic vector builtin framework before inclusion.
- Depends on the corresponding definitions in `sifive-vector-builtins-bases.cc`.

## Integration Points
- Included by code that assembles builtin registries from `bases::` pointers.
- The exported `CP_USE_COPROCESSORS` flag is part of the semantic contract between builtin expansion and call-property handling.

## Risks
- Declaration/definition drift is the main failure mode.
- Because these names feed generated builtin tables, a missing or renamed pointer can break registration in non-obvious places.

## Test/Build Signals
- Build-time linkage or compile errors are the immediate signal for symbol drift.
- Intrinsic registration and codegen tests for SiFive custom vector operations indirectly validate that these declarations remain complete and correctly named.
