# Research: sources/gcc/libgcc/config/sparc/linux-unwind.h

## Purpose
Adds fallback signal-frame unwinding for SPARC Linux in both 32-bit and 64-bit modes, including stack-bias handling and special return-address reconstruction.

## Important APIs/Data Structures
- Functions: sparc64_fallback_frame_state, sparc64_frob_update_context, sparc_fallback_frame_state.
- Key macros/constants: STACK_BIAS, MD_FALLBACK_FRAME_STATE_FOR, MD_FROB_UPDATE_CONTEXT.
- Types/data structures: _Unwind_Context.

## Control Flow
1. Match a Linux signal trampoline sequence at the saved PC, choosing the 32-bit or 64-bit path at compile time.
2. Recover the saved general/FPU registers and caller CFA from the kernel frame layout, accounting for 64-bit `STACK_BIAS` where needed.
3. Synthesize a corrected return-address slot by subtracting SPARC's delayed-return offset and mark the frame as a signal frame.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.
- Exposes libgcc/runtime entrypoints such as sparc64_fallback_frame_state, sparc64_frob_update_context, sparc_fallback_frame_state for compiler-emitted calls or runtime startup hooks.
- Compiled into libgcc unwinder code so exception propagation can cross signal/linkage frames without explicit DWARF CFI.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Signal-frame pattern matching depends on exact kernel/libc trampolines and structure layouts, so OS drift can break unwinding across asynchronous frames.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: exercised indirectly by exception propagation across signal handlers or TPF/Solaris linkage stubs in libgcc unwinder tests.
