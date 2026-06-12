# Research: sources/gcc/libffi/src/powerpc/aix_closure.S

## Purpose
This assembly file implements AIX PowerPC closure entry stubs for regular and Go closures, saving the incoming register state, delegating argument decoding to C helpers, and restoring return values according to the resulting `ffi_type`.

## Important APIs/Data Structures
- `ffi_closure_ASM` / `.ffi_closure_ASM`
- `ffi_go_closure_ASM` / `.ffi_go_closure_ASM`
- Jump tables rooted at `L..60` for return-type-specific epilogues
- Calls to `.ffi_closure_helper_DARWIN` and `.ffi_go_closure_helper_DARWIN`

## Control Flow
The closure entry saves GPR3-GPR10 and FPR1-FPR13 into a synthetic frame, passes the closure context, result buffer, saved GPR area, and saved FPR area to the C helper, then branches through a return-type jump table indexed by the helper’s returned `ffi_type`. Each 16-byte fragment restores the result in the ABI-required register form before unwinding the frame. The Go-closure entry mirrors this pattern but calls the Go-specific helper.

## Dependencies
- AIX TOC/function-descriptor conventions.
- C helpers from `ffi_darwin.c`.
- Shared return-type numbering from generic `ffi_type` definitions.

## Integration Points
- Complements `ffi_prep_closure_loc` and `ffi_prep_go_closure` in `ffi_darwin.c`.
- The saved frame layout must match what `ffi_closure_helper_common` expects for `pgr`, `pfr`, and `rvalue`.

## Risks
- The jump-table epilogues are fixed-width and type-number-indexed, so any `ffi_type` numbering drift or helper mismatch breaks returns.
- Separate 32-bit and 64-bit bodies duplicate logic and can diverge.
- Closure correctness depends on exact placement of saved GPR/FPR blocks relative to the synthetic result area.

## Test/Build Signals
- This file is exercised only by closure tests, not ordinary `ffi_call` tests.
- The presence of a distinct Go-closure path suggests tests should cover both conventional and Go trampolines on AIX.
