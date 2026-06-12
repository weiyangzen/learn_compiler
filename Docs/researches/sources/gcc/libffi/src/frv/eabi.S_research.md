# Research: sources/gcc/libffi/src/frv/eabi.S

## Purpose
This assembly file provides the FR-V EABI outbound call stub for libffi. It is the register/stack bridge that calls `ffi_prep_args_EABI`, invokes the target function, and stores the return value back into the user-provided result area.

## Important APIs/Data Structures
- `ffi_call_EABI`: the only function defined here.
- External dependency: `ffi_prep_args_EABI`.
- Register protocol documented in comments:
  - `gr8`: `ffi_prep_args`
  - `gr9`: `&ecif`
  - `gr10`: `cif->bytes`
  - `gr11`: `cif->flags`
  - `gr12`: `ecif.rvalue`
  - `gr13`: target `fn`

## Control Flow
- The stub creates a fixed frame, saves frame pointer, return address, and inbound helper arguments.
- It subtracts `cif->bytes` from `sp`, calls `ffi_prep_args_EABI`, and treats the returned `gr8` value as the effective post-marshaling stack pointer.
- It reloads up to six outgoing argument registers from the freshly built call frame.
- It always copies `ecif.rvalue` into the hidden parameter register `gr3`, simplifying aggregate returns by avoiding a branch before the target call.
- After invoking the target function, it inspects `cif->flags`:
  - flag `8` means a two-register return, so `gr8` and `gr9` are stored
  - flag `-1` means struct return, so nothing is copied
  - otherwise a single 4-byte result from `gr8` is stored
- Finally it restores the frame and returns.

## Dependencies
- Includes `fficonfig.h` and `ffi.h`.
- Depends on the FR-V C backend providing `ffi_prep_args_EABI` and matching flag semantics.
- Contains special FDPIC call handling under `__FRV_FDPIC__`.

## Integration Points
- This stub is the assembly half of FR-V outbound libffi calls; the C backend prepares `ecif`, return flags, and function pointer inputs.
- The interpretation of `cif->flags` must stay synchronized with the FR-V machine-dependent CIF preparation code elsewhere in libffi.

## Risks
- The code hard-codes magic return-flag values (`8` and `-1`), so a backend change in flag encoding would silently corrupt returns.
- FDPIC and non-FDPIC call sequences differ, increasing portability risk across FR-V toolchain variants.
- There is no closure support in this file; it covers only outbound calls, so FR-V closure behavior must live elsewhere.

## Test/Build Signals
- Successful FR-V builds must provide `ffi_prep_args_EABI` and the correct ABI macros.
- Meaningful runtime validation requires FR-V foreign-call tests spanning integer, 64-bit, and aggregate returns, plus FDPIC builds where applicable.
