# Research: sources/gcc/libffi/src/tile/tile.S

## Purpose
This TILE/TILE-Gx assembly file implements the low-level foreign call and closure entry stubs for libffi on Tilera processors. It is the ABI bridge that moves prepared argument arrays into architectural registers and stack slots, invokes the target, and then materializes return registers back into memory for C-side decoding.

## Important APIs/data structures
- `ffi_call_tile`: entry point used by C code after it has already packed register arguments and stack arguments.
- `ffi_closure_tile`: closure dispatch stub that snapshots incoming argument registers and forwards control to C helper logic.
- `ffi_template_tramp_tile`: runtime-copied trampoline template used by closure setup code.
- Macros such as `REG_SIZE`, `LINKAGE_SIZE`, `NUM_ARG_REGS`, `LOAD_REG`, and `STORE_REG` encode the ABI contract and layout assumptions.

## Control flow
- `ffi_call_tile` builds a stack frame, copies any outgoing stack arguments, loads `r0`-`r9` from the caller-supplied register array, performs `jalr` to the target, then stores `r0`-`r9` back into the original array for later inspection.
- `ffi_closure_tile` saves the incoming register file into a stack buffer, computes pointers to the spilled register block and extra stack arguments, and calls `ffi_closure_tile_inner`.
- After the C helper returns, `ffi_closure_tile` reloads possibly modified return registers and returns to the original caller.
- `ffi_template_tramp_tile` is not called directly by users; it is copied and backpatched so execution reaches `ffi_closure_tile` with the closure pointer encoded in the trampoline.

## Dependencies
- Includes `fficonfig.h` and `ffi.h` for ABI constants such as `FFI_SIZEOF_ARG`.
- Depends on a C helper named `ffi_closure_tile_inner`, which is not defined in this file.
- Uses conditional assembly for `__tilegx__`, changing load/store mnemonics and trampoline materialization details.

## Integration points
- Serves as the assembly partner for TILE-specific C call-preparation and closure code elsewhere in libffi.
- The trampoline template is consumed by closure setup logic that patches in the closure object address and target entrypoint.
- Return-register writeback allows higher-level libffi code to apply type-specific postprocessing without needing architecture-specific C return shims here.

## Risks
- The file hard-codes register counts, linkage layout, and closure entry assumptions; ABI drift would break calls silently.
- Trampoline patching differs between TILE-Gx and non-Gx modes, so wrong code generation mode would corrupt closure dispatch.
- Because return registers are blindly copied back, any mismatch between C-side interpretation and actual ABI return rules will surface as subtle data corruption.

## Test/build signals
- Build-time selection is architecture-specific via TILE preprocessor macros.
- The code contains `.cfi_*` annotations, which is a signal that unwinding/debugging correctness matters for this path.
- No direct self-test lives here; confidence comes from libffi call/closure tests that exercise TILE targets when available.
