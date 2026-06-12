# Research: sources/gcc/libffi/src/cris/sysv.S

## Purpose
This assembly file implements the CRIS SysV low-level call stub and closure trampoline template. It is the ABI-critical layer that actually loads registers, adjusts the stack, calls target functions, and returns values in the form expected by the C half of the backend.

## Important APIs/Data Structures
- `ffi_call_SYSV`: outbound-call helper invoked from `cris/ffi.c`.
- `ffi_cris_trampoline_template`: executable template copied into each closure trampoline.
- Exported constants:
  - `ffi_cris_trampoline_fn_offset`
  - `ffi_cris_trampoline_closure_offset`
- Register protocol is documented in comments: `r10`..`r13` carry helper pointer, `ecif`, byte count, and flags; stack slots carry `rvalue` and target `fn`.

## Control Flow
- `ffi_call_SYSV` saves key registers, reserves `cif->bytes` of stack space, calls `ffi_prep_args`, restores the first four argument words into `r10`..`r13`, and trims the stack according to how much of the marshaled frame is actually passed in registers.
- For struct returns it loads the caller-provided return buffer into `r9` before invoking the target function.
- After the target returns, it stores results back to `ecif.rvalue` depending on `cif->flags`: void/struct do nothing, 64-bit and double copy `r10:r11`, and default scalar returns copy `r10`.
- `ffi_cris_trampoline_template` snapshots `r10`..`r13`, stack, and `r9` into a small data block, then jumps to a patched helper function supplied by `ffi_prep_closure_loc`.

## Dependencies
- Includes `ffi.h` with `LIBFFI_ASM`.
- Depends on constants from `cris/ffitarget.h`.
- Cooperates directly with `ffi_prep_args` and `ffi_prep_closure_inner` in `cris/ffi.c`.

## Integration Points
- The C backend passes `ffi_prep_args`, `extended_cif`, return flags, and target function pointers into `ffi_call_SYSV`.
- Closure setup code copies `ffi_cris_trampoline_template` verbatim and patches the exported offsets.
- The trampoline’s saved-argument layout is consumed exactly by `ffi_prep_closure_inner`.

## Risks
- The stub relies on hand-coded register and stack offsets; even a small mismatch with the C helper contracts breaks every foreign call.
- Return-value handling distinguishes only a few categories, so any CRIS ABI nuance not modeled in `cif->flags` will be lost here.
- The trampoline template is self-relative and patch-based; size or offset mistakes are hard to diagnose and usually fail at runtime.

## Test/Build Signals
- The file uses `.hidden`, `.type`, and explicit size directives, which help linkage but not semantic validation.
- Successful closure tests on CRIS are the strongest signal because both the template and saved-register layout must match C exactly.
