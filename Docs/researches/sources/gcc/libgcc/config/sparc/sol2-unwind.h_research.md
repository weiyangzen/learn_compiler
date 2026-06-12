# Research: sources/gcc/libgcc/config/sparc/sol2-unwind.h

## Purpose
Adds fallback signal-frame unwinding for SPARC Solaris by recognizing libc signal-handler trampolines and walking into the embedded `ucontext_t` to recover register state.

## Important APIs/Data Structures
- Functions: sparc64_is_sighandler, sparc64_frob_update_context, sparc_is_sighandler, MD_FALLBACK_FRAME_STATE_FOR, _Unwind_IsSignalFrame, IS_SIGHANDLER.
- Key macros/constants: IS_SIGHANDLER, MD_FALLBACK_FRAME_STATE_FOR, MD_FROB_UPDATE_CONTEXT.
- Types/data structures: _Unwind_Context, frame, handler_args.
- Included headers: <ucontext.h>, <sys/frame.h>, <sys/stack.h>.

## Control Flow
1. Detect whether the current frame is a Solaris libc signal-handler trampoline using instruction-pattern matching.
2. Walk additional frames when necessary to locate the embedded `ucontext_t`.
3. Populate DWARF frame rules from `uc_mcontext`, reconstruct the return-address column, and apply 64-bit stack-bias fixups through `sparc64_frob_update_context`.

## Dependencies
- Direct headers: <ucontext.h>, <sys/frame.h>, <sys/stack.h>.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.
- Exposes libgcc/runtime entrypoints such as sparc64_is_sighandler, sparc64_frob_update_context, sparc_is_sighandler, MD_FALLBACK_FRAME_STATE_FOR, _Unwind_IsSignalFrame, IS_SIGHANDLER for compiler-emitted calls or runtime startup hooks.
- Compiled into libgcc unwinder code so exception propagation can cross signal/linkage frames without explicit DWARF CFI.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Signal-frame pattern matching depends on exact kernel/libc trampolines and structure layouts, so OS drift can break unwinding across asynchronous frames.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: exercised indirectly by exception propagation across signal handlers or TPF/Solaris linkage stubs in libgcc unwinder tests.
