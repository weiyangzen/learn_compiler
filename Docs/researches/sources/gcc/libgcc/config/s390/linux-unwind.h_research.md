# Research: sources/gcc/libgcc/config/s390/linux-unwind.h

## Purpose
Adds S/390 Linux fallback DWARF unwinding logic for signal frames by recognizing kernel sigreturn trampolines and reconstructing saved general, floating-point, and return-address state from the signal frame layout.

## Important APIs/Data Structures
- Functions: s390_fallback_frame_state.
- Key macros/constants: MD_FALLBACK_FRAME_STATE_FOR.
- Types/data structures: _Unwind_Context, struct, ucontext_.
- Important frame structures: local `sigregs_` plus `_Unwind_Context` and `_Unwind_FrameState` from libgcc unwinder internals.

## Control Flow
1. Inspect the return-address bytes to detect `sigreturn` or `rt_sigreturn` trampolines.
2. Distinguish legacy versus newer signal-frame layouts and locate the saved register block.
3. Compute the caller CFA from saved `%r15`, mark saved GPR/FPR slots, synthesize a return-address column from the saved PSW, and flag the frame as a signal frame when appropriate.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.
- Exposes libgcc/runtime entrypoints such as s390_fallback_frame_state for compiler-emitted calls or runtime startup hooks.
- Compiled into libgcc unwinder code so exception propagation can cross signal/linkage frames without explicit DWARF CFI.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Signal-frame pattern matching depends on exact kernel/libc trampolines and structure layouts, so OS drift can break unwinding across asynchronous frames.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: exercised indirectly by exception propagation across signal handlers or TPF/Solaris linkage stubs in libgcc unwinder tests.
