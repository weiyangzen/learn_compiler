# Research: sources/gcc/libffi/src/powerpc/ppc_closure.S

## Purpose
This assembly file implements 32-bit PowerPC SYSV closure entry, Go closure entry, return-register reconstruction, and the optional static trampoline table.

## Important APIs/data structures
- Entry points:
  - `ffi_closure_SYSV`
  - `ffi_go_closure_sysv`
  - `trampoline_code_table` under `FFI_EXEC_STATIC_TRAMP`
- External helper: `ffi_closure_helper_SYSV`.
- The jump-table root `.Lret_type0` plus special handlers `.Lstruct567` and `.Luint128`.
- Saved register blocks:
  - GPR argument save area at offsets `16..44(%r1)`
  - FPR save area at offsets `48..104(%r1)`
  - Return scratch area at `112(%r1)`

## Control flow
`ffi_closure_SYSV` allocates a fixed 144-byte frame, saves LR, spills incoming GPR arguments `%r3`-`%r10`, and saves `%f1`-`%f8` when FPRs are enabled. It then loads `closure->cif`, `closure->fun`, and `closure->user_data`, constructs pointers to the return scratch space, saved GPR block, saved FPR block, and caller overflow stack area, and calls `ffi_closure_helper_SYSV`.

The helper returns a type code in `%r3`. The assembly multiplies that code by 16 and branches through a fixed-width jump table rooted at `.Lret_type0`. Each table slot reconstructs the ABI-visible return registers from the scratch area: simple integers into `%r3`, 64-bit values into `%r3/%r4`, floating-point values into `%f1/%f2`, and PowerPC-specific pseudo-types into endianness-aware GPR patterns. `.Lstruct567` repairs big-endian five-, six-, and seven-byte small-struct returns by shifting across `%r3/%r4`. `.Luint128` restores a 128-bit software-float long-double style return across `%r3`-`%r6`.

`ffi_go_closure_sysv` is a thin variant that sources `cif` and `fun` from the Go closure layout and uses the closure pointer itself as user data before joining the shared closure body.

The static trampoline table emits a repeated sequence that recovers a parameter block address relative to the current slot, loads target code and closure data, and branches to the target.

## Dependencies
- `fficonfig.h`, `ffi.h`, local `internal.h`, and `<powerpc/asm.h>`.
- The 32-bit C closure helper and PowerPC pseudo-type numbering from `ffitarget.h`.

## Integration points
- Depends directly on `ffi_closure_helper_SYSV` from `ffi_sysv.c` for argument reconstruction and return classification.
- Must stay synchronized with `FFI_SYSV_TYPE_SMALL_STRUCT` and `FFI_TYPE_UINT128` definitions in `ffitarget.h`.
- Shares static trampoline geometry with `powerpc/internal.h`.

## Risks
- The jump table assumes exact type-code ordering; adding or renumbering PowerPC-specific pseudo-types without updating this file will misdispatch returns.
- Big-endian special cases for byte/halfword and 5-7 byte structs are hand-coded and easy to regress.
- Because the file returns data from a scratch buffer rather than directly from the callback, the buffer layout must remain stable across C and assembly.

## Test/build signals
- Distinct little-endian and big-endian code paths indicate endian coverage matters.
- The assembly explicitly supports Go closures and static trampolines as separate integration modes.
- `.cfi_*` directives and fixed frame sizes suggest runtime unwinding/debugger compatibility is expected.
