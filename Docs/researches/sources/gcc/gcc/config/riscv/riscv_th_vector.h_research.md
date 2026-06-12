# Research: sources/gcc/gcc/config/riscv/riscv_th_vector.h

## Purpose
This header is the public include file for T-Head's `XTheadVector` intrinsic API. Instead of defining the full type and function surface in C, it delegates intrinsic injection to GCC via a target-specific pragma.

## Important APIs/Data Structures
- Include guard `__RISCV_TH_VECTOR_H`.
- Extension gate `__riscv_xtheadvector`; compilation stops with `#error` if the extension is unavailable.
- `#pragma riscv intrinsic "xtheadvector"` is the key API surface: it instructs GCC to synthesize the vector types and intrinsic declarations.
- Includes `stdint.h` and `stddef.h` only for basic type dependencies.

## Control Flow
- Preprocessor control is simple: if `__riscv_xtheadvector` is not predefined, the header hard-fails.
- Otherwise the pragma is emitted inside `extern "C"` guards.
- There is no runtime control flow and almost no local declaration logic; the heavy lifting is deferred to compiler intrinsic machinery.

## Dependencies
- Depends on GCC support for the `riscv intrinsic` pragma and on backend registration of the `xtheadvector` intrinsic family.
- Implicitly depends on T-Head vector builtin descriptions elsewhere in the RISC-V backend, especially the `.def` tables and T-Head support code.

## Integration Points
- User code includes this header to gain access to T-Head vector types and builtins.
- The pragma couples this file to the backend's intrinsic-generation pipeline rather than to handwritten declarations.
- This wrapper is the public frontend-facing bridge for the T-Head vector backend implementation.

## Risks
- If pragma support or the backend intrinsic registry changes, this header remains syntactically valid but becomes functionally incomplete.
- The short form hides a large amount of implicit behavior, so regressions can appear far from this file.
- The hard `#error` path makes predefined macro correctness essential for user experience.

## Test/Build Signals
- Inclusion tests under `-march` strings with and without `xtheadvector` are the primary signal.
- Any backend regression in pragma-based intrinsic synthesis typically surfaces as missing declarations, wrong overloads, or parser failures in user code that includes this header.
