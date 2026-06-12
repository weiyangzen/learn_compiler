# Research: sources/gcc/libgcc/config/arm/unwind-arm.c

## Purpose
This file is the main ARM EHABI unwinder implementation for libgcc. It manages virtual register sets, decodes exception index/table metadata, coordinates personality routines, and performs frame unwinding including optional coprocessor and PAC state handling.

## Important APIs/data structures
- Core register container: `struct core_regs`.
- Coprocessor/pseudo-register containers: `struct vfp_regs`, `struct vfpv3_regs`, `struct wmmxd_regs`, `struct wmmxc_regs`, `struct pseudo_regs`.
- Stage-specific VRS layouts: `phase1_vrs` and `phase2_vrs`.
- VRS operations: `_Unwind_VRS_Get`, `_Unwind_VRS_Set`, `_Unwind_VRS_Pop`.
- Personality entry points: `__aeabi_unwind_cpp_pr0`, `__aeabi_unwind_cpp_pr1`, `__aeabi_unwind_cpp_pr2`.
- Core frame helpers: `__gnu_unwind_frame`, `_Unwind_GetRegionStart`, `_Unwind_GetLanguageSpecificData`.

## Control flow
- Defines VRS storage used during phase 1 and phase 2 unwinding, including lazy-save flags for VFP/WMMX state.
- `restore_non_core_regs` restores deferred coprocessor state after phase 1.
- `_Unwind_VRS_Get` and `_Unwind_VRS_Set` mediate access to core and PAC pseudo-registers; unsupported register classes return not-implemented or failed statuses.
- `_Unwind_VRS_Pop` is the main state mutation routine: it pops core registers directly from the virtual stack, or for VFP/WMMX it demand-saves the current hardware state, patches saved-memory images from stack data, and restores hardware registers from the modified image.
- `selfrel_offset31` decodes ARM EHABI self-relative table entries, and `__gnu_unwind_get_pr_addr` maps compact personality indices to actual routine addresses.
- Personality entry points are thin wrappers that delegate to `__gnu_unwind_pr_common` from the shared include file.
- `__gnu_unwind_frame` initializes an unwind-byte stream from the cached exception table pointer and calls `__gnu_unwind_execute`.
- Region-start and LSDA accessors locate metadata inside the current `_Unwind_Control_Block`.

## Dependencies
- Includes `unwind.h` and `unwind-arm-common.inc`.
- Relies on assembly helpers from `libunwind.S` for saving/restoring VFP and WMMX registers and restoring core registers.
- Calls the opcode interpreter in `pr-support.c` through shared unwinder flows.
- Uses weak/optional personality routines and FreeBSD-specific IP accessor variants.

## Integration points
- Central runtime for ARM exception propagation in libgcc and language runtimes.
- Coordinates with `.ARM.exidx`/`.ARM.extab` metadata produced by the compiler and linker.
- Supports PAC pseudo-register unwinding, VFP, VFPv3, and iWMMXt register classes, allowing richer architectural state restoration.
- Exposes ARM EHABI-mandated personality entry points and VRS APIs consumed by language runtimes and the generic unwinder flow.

## Risks
- Binary layout coupling with `libunwind.S` is strict; any divergence in `phase2_vrs` layout or save ordering will break unwinding.
- Lazy coprocessor save/restore logic is intricate and architecture-sensitive.
- This file mixes ABI surface, hardware-state manipulation, and metadata decoding; regressions can manifest as crashes far from the point of failure.
- Some register classes are deliberately not implemented in `Get`/`Set`, so future extensions need coordinated support, not piecemeal edits.

## Test/build signals
- `#pragma GCC target ("general-regs-only")` indicates the implementation must avoid accidental FP instructions except through explicit helpers.
- The presence of FreeBSD-specific `_Unwind_GetIP` overrides and PAC support shows cross-platform ARM unwind policy is encoded here.
- Use of `unwind-arm-common.inc` signals this file is part of a broader shared unwinder design rather than a standalone implementation.
