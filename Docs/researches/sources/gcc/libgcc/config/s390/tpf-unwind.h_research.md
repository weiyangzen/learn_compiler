# Research: sources/gcc/libgcc/config/s390/tpf-unwind.h

## Purpose
Extends the S/390 unwinder for TPF-specific linkage stubs and stack layouts. It provides both fallback frame recovery and a helper that rewrites exception return targets to pass through the correct PAT stub.

## Important APIs/Data Structures
- Functions: __isPATrange, __isSkipResetAddr, s390_fallback_frame_state, __tpf_eh_return.
- Key macros/constants: CP_CNF, cinfc_fast, CINFC_CMRESET, CINTFC_CMCENBKST, CINTFC_CMCENBKED, ICST_CRET, ICST_SRET, MD_FALLBACK_FRAME_STATE_FOR, CURRENT_STACK_PTR, PREVIOUS_STACK_PTR, RA_OFFSET, R15_OFFSET, TPFAREA_OFFSET, TPFAREA_SIZE, INVALID_RETURN, LOWCORE_PAGE3_ADDR, and 1 more.
- Types/data structures: _Unwind_Context.
- Included headers: <dlfcn.h>, <stdbool.h>.
- Important frame/data concepts: TPF PAT-range probes, stack linkage offsets such as `ICST_CRET`/`ICST_SRET`, and `Dl_info` module matching.

## Control Flow
1. `s390_fallback_frame_state` checks whether the return address is in PAT linkage/reset code and chooses a PAT-specific or normal stack layout.
2. It reconstructs CFA and saved-register rules for the unwinder, with special handling for `%r14` return slots in linkage stubs.
3. `__tpf_eh_return` walks stack frames, identifies a PAT stub in the same module as the unwind target via `dladdr`, copies TPF private linkage state, rewrites the destination return slot, and returns the stub address that the unwinder should jump through.

## Dependencies
- Direct headers: <dlfcn.h>, <stdbool.h>.

## Integration Points
- Included by target-specific libgcc or unwinder sources to parameterize shared runtime templates.
- Exposes libgcc/runtime entrypoints such as __isPATrange, __isSkipResetAddr, s390_fallback_frame_state, __tpf_eh_return for compiler-emitted calls or runtime startup hooks.
- Compiled into libgcc unwinder code so exception propagation can cross signal/linkage frames without explicit DWARF CFI.

## Risks
- Macro-heavy configuration can fail indirectly: a wrong constant or alias tends to surface as miscompiled shared runtime code rather than a local build error.
- Signal-frame pattern matching depends on exact kernel/libc trampolines and structure layouts, so OS drift can break unwinding across asynchronous frames.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Build signal: breakage usually appears in downstream soft-fp, unwinder, or CRT objects that include this header rather than in standalone compilation.
- Test signal: exercised indirectly by exception propagation across signal handlers or TPF/Solaris linkage stubs in libgcc unwinder tests.
