# Research: sources/gcc/libffi/src/powerpc/linux64.S

## Purpose
This assembly file implements the 64-bit PowerPC Linux foreign-call bridge `ffi_call_LINUX64`. It loads the argument frame produced by the 64-bit PowerPC C backend, invokes the target function under the correct ELFv1/ELFv2 calling convention, and stores the return value back to libffi-managed memory.

## Important APIs/data structures
- Entry point: `ffi_call_LINUX64`.
- External dependency: `ffi_prep_args64`, which populates the outbound stack/register save area before the actual foreign call.
- ABI-specific return labels:
  - `.Ldone_return_value`
  - `.Lvec_return_value`
  - `.Lfp_return_value`
  - `.Lfloat_return_value`
  - `.Lstruct_return_value`
  - `.Lfloat_homog_return_value`
  - `.Lvec_homog_or_small_struct`
  - `.Lsmall_struct`
- Inputs in registers follow the backend contract: function address, result pointer, flags, closure/static-chain value, and stack adjustment size.

## Control flow
The prologue saves LR and nonvolatile registers, expands the stack by the byte count passed in `%r8`, and preserves the TOC pointer for the eventual indirect call. It then calls `ffi_prep_args64`, passing the new stack pointer so the C helper can lay out GPR, FPR, vector, and overflow arguments in the reserved frame.

After setup, the routine loads the target address into CTR, transfers selected flag bits into condition registers, and reloads argument GPRs from the prepared frame. If the flags indicate floating-point or vector arguments, it also restores the corresponding FPRs and Altivec registers from the frame before executing `bctrl`.

On return, the function restores the TOC and dispatches on return-type bits encoded in the flags. Integer-like returns are copied from `%r3`/`%r4`; floating-point returns come from `%f1` and optionally `%f2`; vector returns come from `%v2`; homogeneous float/double/vector aggregate returns stream multiple FPR or vector registers into memory; and small-struct returns are copied from GPRs. Finally the epilogue restores saved registers and returns to the caller.

## Dependencies
- `fficonfig.h` and `ffi.h` for ABI constants and `FFI_TRAMPOLINE_SIZE`-adjacent definitions.
- PowerPC64 ELF ABI details, including ELFv1 function descriptors and ELFv2 localentry/TOC rules.
- The unlisted PowerPC64 C backend that provides `ffi_prep_args64` and the flag encoding consumed here.

## Integration points
- Directly paired with the PowerPC64 C-side argument builder; the frame offsets and condition-register bits must match exactly.
- Supports both ELFv1 descriptor calls and ELFv2 direct-entry calls, so it is part of libffi's loader/ABI portability layer.
- Closure/static-chain support is carried through saved `%r7` and restored around the foreign call.

## Risks
- Return decoding is heavily encoded in condition-register bits; any drift from the C backend's flag layout will mis-store results.
- ELFv1 versus ELFv2 TOC handling is subtle; mistakes would break indirect calls even when argument marshalling is correct.
- Vector and homogeneous aggregate paths rely on exact frame offsets and register counts, making them sensitive to backend layout changes.

## Test/build signals
- Preprocessor branches cover ELFv1 versus ELFv2 and PC-relative versus TOC-based entry setup.
- The file advertises Altivec support with `.machine altivec`, so vector-call tests are relevant.
- CFI directives and `.size` metadata indicate this code is expected to support unwinding and debugger visibility in addition to normal execution.
