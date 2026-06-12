# Research: sources/gcc/libffi/src/arm/sysv.S

## Purpose
This is the GNU-style ARM assembly glue for libffi. It handles direct calls for SYSV and VFP ABIs, captures incoming arguments for closures, reloads return registers after callbacks, and optionally provides static or table-based trampoline entry code.

## Important APIs/Data Structures
Key symbols are `ffi_call_SYSV`, `ffi_call_VFP`, `ffi_closure_SYSV`, `ffi_closure_VFP`, `ffi_go_closure_SYSV`, `ffi_go_closure_VFP`, `ffi_closure_ret`, `ffi_closure_*_alt`, `trampoline_code_table`, `ffi_closure_trampoline_table_page`, and `ffi_arm_trampoline`. It relies on `ARM_TYPE_*` and trampoline constants from `internal.h`.

## Control Flow
`ffi_call_VFP` conditionally loads VFP registers then falls through to `ffi_call_SYSV`, which installs the prepared stack, loads core registers, calls the target, and jumps through a return-type table to store results. Closure entry points save argument registers, optionally save VFP state, load closure metadata, allocate a local `closure_frame`, and call `ffi_closure_inner_*` in C. The shared `ffi_closure_ret` table then reloads return registers and unwinds. Optional sections implement static trampoline tables, Mach trampoline-table pages, and platform-specific dynamic trampoline snippets.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, `ffi_cfi.h`, `internal.h`, and optionally `mach/machine/vm_param.h`. It is coordinated with `src/arm/ffi.c` and, through trampoline policy, with `configure.ac`.

## Integration Points
This file is the instruction-level executor for all of the ARM policy decisions in `ffi.c`, including VFP register placement, structure returns, and closure-result publication. Its dynamic and static trampoline code is also consumed indirectly by `ffi_prep_closure_loc`.

## Risks
The file multiplexes many concerns: ARM versus Thumb/Windows quirks, unwind metadata, SYSV versus VFP, closures, Go closures, and multiple trampoline modes. The jump-table dispatch and mixed core/VFP save areas are the most brittle points.

## Test/Build Signals
Successful assembly on ELF and Mach targets plus passing ARM soft-float/hard-float call and closure tests are the primary signals. Debugging/unwinding through these frames is also an important check because this file emits conditional CFI directives.
