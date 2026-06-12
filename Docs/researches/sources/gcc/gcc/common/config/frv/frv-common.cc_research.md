# Research: sources/gcc/gcc/common/config/frv/frv-common.cc

## Purpose
This file defines FR-V's common default target-flag bundle.

## Important APIs/Data Structures
The important logic is macro-level: `MASK_DEFAULT_ALLOC_CC` optionally depends on `DEFAULT_NO_ALLOC_CC`, and `TARGET_DEFAULT_TARGET_FLAGS` assembles the FR-V default feature set including condition moves, conditional execution, VLIW branch behavior, and nested CE support.

## Control Flow
There is no runtime control flow. The file simply computes the default target flags and exports `targetm_common`.

## Dependencies
It depends on FR-V target-flag macros and the common hook initializer path.

## Integration Points
The default flag bundle shapes every FR-V compilation unless later code overrides specific options.

## Risks
This file is effectively a policy declaration for baseline FR-V code generation. A wrong default flag changes backend behavior globally and may not surface until codegen or scheduling differences appear.

## Test/Build Signals
Signals are FR-V option-default tests and successful backend compilation with the expected baseline features enabled.
