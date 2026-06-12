# Research: sources/gcc/libgcc/config/arm/unwind-arm-vxworks.c

## Purpose
This file adapts ARM EHABI unwinding for VxWorks downloadable kernel modules by supplying symbols that the common unwinder expects but the kernel environment may not provide.

## Important APIs/data structures
- `__EIT_entry` models ARM exception index entries with `fnoffset` and `content`.
- Exported helper: `__gnu_Unwind_Find_exidx(void *pc, int *nrec)`.
- Weak fallback: `__cxa_type_match()`.
- External linker symbols: `__exidx_start`, `__exidx_end`.
- VxWorks private hook: `_func_moduleExidxGet` from `moduleLibP.h`.

## Control flow
- File body is excluded for RTP builds via `#ifndef __RTP__`.
- `__gnu_Unwind_Find_exidx` first tries `_func_moduleExidxGet` to refine the effective exidx range for the module containing `pc`.
- If the hook is unavailable or does not return a range, it falls back to the linker-provided `__exidx_start`/`__exidx_end`.
- It computes record count as `pend - pstart` and returns the chosen start pointer.
- `__cxa_type_match` is a weak dummy returning null so libstdc++ can override it when present.

## Dependencies
- Depends on VxWorks private kernel module APIs and linker-provided exidx symbols.
- Cooperates with the generic ARM unwinder that looks for `__gnu_Unwind_Find_exidx` and `__cxa_type_match`.

## Integration points
- Enables the common libgcc ARM unwinder to operate correctly inside VxWorks kernel modules, not just RTPs.
- The weak `__cxa_type_match` placeholder lets C++ exception support work when libstdc++ is linked, while still satisfying symbol resolution for kernel-only scenarios.

## Risks
- Uses private VxWorks headers/APIs, so toolchain or OS version drift could break compatibility.
- Falling back to global `__exidx_start/end` may be insufficient if module metadata is not arranged correctly.
- The dummy `__cxa_type_match` is only a placeholder; behavior is incomplete without the proper C++ runtime override.

## Test/build signals
- `#ifndef __RTP__` is a strong build signal that kernel-module and RTP unwind environments differ materially.
- The comments explicitly document why weak references alone are insufficient for ARM VxWorks kernel modules.
