# Research: sources/gcc/libffi/src/nios2/sysv.S

## Purpose
This assembly file provides the low-level Nios II call and closure entry stubs that the C implementation cannot express safely: stack frame setup, register transfer, and closure argument spilling.

## Important APIs/Data Structures
- `ffi_call_sysv`: assembly call engine used by `nios2/ffi.c`.
- `ffi_closure_sysv`: common closure entry point jumped to by generated trampolines.
- DWARF CFI directives attached to both functions.

## Control Flow
`ffi_call_sysv` saves callee state, allocates `nbytes` of argument space, calls the C `arghook`, loads the first 16 argument bytes into `r4`-`r7`, and then calls the user function. It returns with results still in `r2/r3` for C post-processing. `ffi_closure_sysv` spills incoming `r4`-`r7` into a synthetic varargs-style stack image, passes the argument block in `r4`, the closure pointer from `r10` in `r5`, and the helper address from `r9`, then returns after the helper populates result registers.

## Dependencies
- Includes `fficonfig.h` and `ffi.h` under `LIBFFI_ASM`.
- Called from `nios2/ffi.c`.
- Expects trampolines to preload `r9` with `ffi_closure_helper` and `r10` with the closure object.

## Integration Points
- The prologue layout matches the comments and stack arithmetic in `ffi_prep_args` and `ffi_closure_helper`.
- Closure trampolines generated in `ffi_prep_closure_loc` jump directly into `ffi_closure_sysv`.

## Risks
- The code assumes the first 16 argument bytes always exist; `ffi_prep_cif_machdep` must preserve that invariant.
- Register assignment for helper entry is hardwired. Any C-side helper signature change would break closures immediately.
- Result handling is split between assembly and C, so mismatched assumptions about `r2/r3` width or lifetime are fragile.

## Test/Build Signals
- Presence of `.cfi_*` directives suggests unwind-aware assembly that should survive exception/unwind tests.
- The file has no type branching of its own; correctness is best validated by cross-checking with `ffi.c` call and closure tests on Nios II.
