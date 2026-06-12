# Research: sources/gcc/libgcc/config/riscv/shadow-stack-unwind.h

## Purpose
This header extends libgcc unwinding for RISC-V shadow-stack support, allowing exception unwinding to keep the shadow stack synchronized and to validate return addresses during phase 2.

## Important APIs/Data Structures
- Redefines `_Unwind_Frames_Extra(x)`.
- Redefines `_Unwind_Frames_Increment(exc, context, frames)`.
- Uses `LIBGCC2_UNITS_PER_WORD` from `__riscv_xlen / 8`.
- Uses shadow-stack instructions/CSRs: `ssrdp`, `csrw ssp`, `sspush`, `sspopchk`.

## Control Flow
- `_Unwind_Frames_Extra(x)` reads the current shadow-stack pointer, advances it by `x * wordsize`, chunking large advances into 4096-byte steps and issuing push/pop check pairs to keep hardware state coherent.
- `_Unwind_Frames_Increment` increments frame count, then during active exception unwinding checks that the shadow-stack return address matches `_Unwind_GetIP(context)` for non-signal frames, otherwise returns `_URC_FATAL_PHASE2_ERROR`.

## Dependencies
- Depends on Zicfiss hardware support and unwinder internals/macros.
- Included from `linux-unwind.h` when `__riscv_zicfiss` is enabled.

## Integration Points
- Extra unwind behavior for RISC-V control-flow-integrity shadow stacks.
- Protects exception propagation from shadow-stack divergence.

## Risks
- Very architecture- and extension-specific; incorrect pointer math or validation would break EH under shadow-stack execution.
- The 4096-byte chunking is a hardware/CSR interaction detail that is easy to regress.

## Test/Build Signals
- Relevant tests are exception unwinding with shadow stack enabled, including deep unwinds and deliberate mismatch detection.
