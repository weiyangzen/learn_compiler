# Research: sources/gcc/libffi/src/powerpc/linux64_closure.S

## Purpose
This assembly file implements PowerPC64 Linux closure entry points, Go-closure entry points, and the optional static trampoline code table for executable trampolines. It saves incoming register state, calls the C closure helper, and restores the appropriate return registers for the original caller.

## Important APIs/data structures
- Entry points:
  - `ffi_closure_LINUX64`
  - `ffi_go_closure_linux64`
  - `trampoline_code_table` when `FFI_EXEC_STATIC_TRAMP` is enabled
- External C helper: `ffi_closure_helper_LINUX64`.
- Key frame macros:
  - `STACKFRAME`
  - `PARMSAVE`
  - `RETVAL`
- Return-type dispatch labels restore different register classes from the `RETVAL` area.

## Control flow
`ffi_closure_LINUX64` begins by finding the closure's `cif`, reading its flags, and deciding whether the caller already provided a parameter save area. It then spills `%r3`-`%r10` into that save area, stores LR, and loads `closure->cif`, `closure->fun`, and `closure->user_data` into the argument registers for the C helper path. Both ordinary closures and Go closures join at `.Ldoclosure`, where the routine saves `%f1`-`%f13` and, when vector support is enabled, the incoming vector registers as well. It allocates a private frame whose `RETVAL` region acts as scratch storage for the helper.

The code then calls `ffi_closure_helper_LINUX64`, which interprets the saved arguments and writes the canonical result into the `RETVAL` area. On return, the assembly dispatches through a dense jump table keyed by the helper's returned type code. Each case reloads the ABI-correct return registers from `RETVAL`: integer/GPR values into `%r3`/`%r4`, scalar floats/doubles into `%f1`/`%f2`, vector values into `%v2` onward, or homogeneous aggregate returns across multiple FPR/vector registers. Small-struct cases include big-endian fixups for right-justified sub-doubleword structs before the epilogue restores LR and releases the frame.

`ffi_go_closure_linux64` is a variant entry that sources `cif` and `fun` from the Go closure layout and passes the closure object itself as user data, then branches into the same save/helper/return logic.

When static trampolines are enabled, `trampoline_code_table` emits an aligned table of tiny trampoline stubs. Each stub loads its parameter block from a parallel mapping and branches to the real target code with the closure pointer in `%r11`.

## Dependencies
- `fficonfig.h`, `ffi.h`, and local `internal.h`.
- PowerPC64 closure helper written in C.
- Trampoline mapping constants from `internal.h`.
- PowerPC64 ABI support for ELFv1/ELFv2, optional vector registers, and optional PC-relative code generation.

## Integration points
- Consumes closure layouts established by `ffi_prep_closure_loc` in the PowerPC64 C backend.
- Shares return-type numbering with PowerPC pseudo-types such as `FFI_V2_TYPE_VECTOR_HOMOG` and `FFI_V2_TYPE_SMALL_STRUCT`.
- Static trampoline consumers depend on `trampoline_code_table` sizing matching `PPC_TRAMP_MAP_SIZE / PPC_TRAMP_SIZE`.

## Risks
- The helper return code and this jump table must remain perfectly synchronized; pseudo-type renumbering in headers or C code would break closures.
- Big-endian small-struct fixup logic is specialized and easy to desynchronize from C-side struct classification.
- The file multiplexes several ABI variants and optional vector support, so seemingly local edits can affect only a subset of platforms and be hard to catch without wide coverage.

## Test/build signals
- Multiple compile-time branches cover ELFv1, ELFv2, vector-enabled builds, Go closures, and static trampolines.
- CFI annotations indicate unwinding expectations for closure frames.
- The explicit `RETVAL`-based return reconstruction shows that closure tests should validate both scalar and aggregate return classes, not just argument decoding.
