# Research: sources/gcc/libgcc/config/sh/linux-unwind.h

## Purpose
Provides SuperH Linux fallback signal-frame unwinding by pattern-matching the kernel sigreturn trampoline and mapping saved general and FPU state from `sigcontext` into libgcc's DWARF frame model.

## Important APIs/Data Structures
- Functions: sh_fallback_frame_state.
- Key macros/constants: SH_DWARF_FRAME_GP0, SH_DWARF_FRAME_FP0, SH_DWARF_FRAME_XD0, SH_DWARF_FRAME_PR, SH_DWARF_FRAME_GBR, SH_DWARF_FRAME_MACH, SH_DWARF_FRAME_MACL, SH_DWARF_FRAME_PC, SH_DWARF_FRAME_SR, SH_DWARF_FRAME_FPUL, SH_DWARF_FRAME_FPSCR, MD_FALLBACK_FRAME_STATE_FOR.
- Types/data structures: _Unwind_Context, sigcontext, rt_sigframe.
- Included headers: <signal.h>, <sys/ucontext.h>, "insn-constants.h".

## Control Flow
Entry logic is centered on `sh_fallback_frame_state`.

## Dependencies
- Direct headers: <signal.h>, <sys/ucontext.h>, "insn-constants.h".

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.
- Exposes libgcc/runtime entrypoints such as sh_fallback_frame_state for compiler-emitted calls or runtime startup hooks.
- Compiled into libgcc unwinder code so exception propagation can cross signal/linkage frames without explicit DWARF CFI.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Signal-frame pattern matching depends on exact kernel/libc trampolines and structure layouts, so OS drift can break unwinding across asynchronous frames.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: exercised indirectly by exception propagation across signal handlers or TPF/Solaris linkage stubs in libgcc unwinder tests.
