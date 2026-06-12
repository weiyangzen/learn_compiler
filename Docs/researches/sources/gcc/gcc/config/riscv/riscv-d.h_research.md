# Research: sources/gcc/gcc/config/riscv/riscv-d.h

## Purpose
This header provides the D frontend hook declarations and macro bindings for the RISC-V target. It is the thin interface layer that tells the D frontend which target-specific functions implement its CPU version and target-info hooks.

## Important APIs/Data Structures
- Declarations:
  - `extern void riscv_d_target_versions (void);`
  - `extern void riscv_d_register_target_info (void);`
- Hook macros:
  - `TARGET_D_CPU_VERSIONS`
  - `TARGET_D_REGISTER_CPU_TARGET_INFO`

## Control Flow
The header itself has no runtime control flow. Its role is preprocessor-level wiring: code that includes this header and references the D target hook macros will resolve them to the implementations in `riscv-d.cc`.

## Dependencies
The header depends on `riscv-d.cc` providing the declared functions. It also assumes the includer participates in the D frontend’s target hook contract for `TARGET_D_CPU_VERSIONS` and `TARGET_D_REGISTER_CPU_TARGET_INFO`.

## Integration Points
- Bridges the D frontend hook names to RISC-V-specific implementations.
- Keeps the frontend/backend connection centralized in a single target header instead of repeating function names at each call site.

## Risks
This file is small but high leverage. Any signature mismatch between declarations and definitions breaks the D target integration at compile time. Any accidental remapping of the macros would silently redirect frontend hooks to the wrong implementation.

## Test/Build Signals
There are no direct tests. Problems normally surface at compile time through missing declarations, duplicate definitions, or failure to satisfy the D frontend target hook interface.
