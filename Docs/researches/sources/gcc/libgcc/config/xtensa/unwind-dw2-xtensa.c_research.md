# Research: sources/gcc/libgcc/config/xtensa/unwind-dw2-xtensa.c

## Purpose
This file provides Xtensa-specific DWARF2 frame unwinding for libgcc when the target is using DWARF exceptions rather than SJLJ exceptions. Its main reason to exist is that Xtensa windowed-register save areas do not map cleanly onto the generic DWARF register recovery model, so libgcc carries a reduced custom unwinder that understands Xtensa stack frame layout and reconstructs caller state with less metadata and less code than the generic implementation.

## Important APIs and Data Structures
`struct _Unwind_Context` is the central runtime state. Unlike the generic unwinder, it tracks register windows in four save-area pointers (`reg[4]`) instead of individual register locations, and it stores both `cfa` and `sp` because Xtensa keeps part of the save area below the current stack pointer. It also caches `ra`, `ra_high_bits`, LSDA/bases metadata, a signal-frame flag bit inside `flags`, and a version field reserved for future expansion.

The public-style unwinder accessors implemented here include `_Unwind_GetGR`, `_Unwind_SetGR`, `_Unwind_GetCFA`, `_Unwind_GetIP`, `_Unwind_GetIPInfo`, `_Unwind_SetIP`, `_Unwind_GetLanguageSpecificData`, `_Unwind_GetRegionStart`, `_Unwind_GetDataRelBase`, `_Unwind_GetTextRelBase`, and `_Unwind_FindEnclosingFunction`. These form the target-specific substrate expected by the generic `unwind.inc` template that is included near the end of the file.

The file depends on the reduced `_Unwind_FrameState` definition from `unwind-dw2-xtensa.h`. Key internal helpers are:
- `extract_cie_info`, which parses CIE augmentation fields and records personality, FDE encoding, LSDA encoding, and signal-frame markers.
- `uw_frame_state_for`, which finds the caller FDE with `_Unwind_Find_FDE`, decodes LSDA information, falls back to `MD_FALLBACK_FRAME_STATE_FOR` when available, detects end-of-stack, and infers the Xtensa window size from saved return-address bits.
- `uw_update_context_1` and `uw_update_context`, which rotate register-window save areas and compute the caller return address.
- `uw_init_context_1`, which seeds the top-of-stack context using compiler builtins.
- `uw_install_context`, a macro wrapper around `__builtin_eh_return` that copies only the save areas needed for the assumed window size of 8.

## Control Flow
Runtime unwinding starts from the template code in `unwind.inc`, which calls the local helpers defined here. `uw_init_context` uses `__builtin_unwind_init`, `__builtin_dwarf_cfa`, and `__builtin_return_address` to create an initial `_Unwind_Context`. The initialization path intentionally records the outer frame CFA and return address, then calls `uw_update_context_1` once with a synthetic frame-state so the save-area pointers line up with Xtensa’s calling convention before real unwinding begins.

For each step up the stack, `uw_frame_state_for` resolves unwind metadata for the current return address. If an FDE exists, it parses the CIE augmentation string, then walks the FDE augmentation to decode LSDA and personality-related data. If no FDE exists, the function optionally delegates to `MD_FALLBACK_FRAME_STATE_FOR`, which is important for signal trampolines or nonstandard frames supplied by the target support layer. After metadata handling, the function treats a zeroed saved `a0` as end-of-stack and otherwise derives the window size from the top two bits of the saved return address.

State advancement then happens through `uw_update_context`. For normal frames, `uw_update_context_1` computes the next CFA from the current frame, maps `a0-a3` to the save area below the stack pointer, finds extra save areas beneath the next CFA for larger register windows, and rotates remaining register slots from the previous frame context. For signal frames, it instead trusts the signal-save block recorded in `_Unwind_FrameState`. `uw_update_context` then computes the new return address either from `signal_ra` or by masking the saved return-address field with `XTENSA_RA_FIELD_MASK` and restoring the previously cached high bits.

When unwinding lands on a handler, `uw_install_context` copies relevant save-area words from the target frame into the current frame and transfers control via `__builtin_eh_return`. The inclusion of `unwind.inc` means this file supplies the machine-dependent hooks while the shared libgcc unwinding algorithm supplies phase-1/phase-2 exception logic.

## Dependencies
The file includes libgcc target headers (`tconfig.h`, `tm.h`, `libgcc_tm.h`), DWARF/unwind support headers (`dwarf2.h`, `unwind.h`, `unwind-pe.h`, `unwind-dw2-fde.h`), and the Xtensa-local frame-state header (`unwind-dw2-xtensa.h`). It also includes `md-unwind-support.h`, which may define target fallback unwinding behavior, and `unwind.inc`, which consumes the helpers defined here to generate the standard libgcc unwinder entry points.

Key external APIs are `_Unwind_Find_FDE`, `get_cie`, `read_uleb128`, `read_sleb128`, `read_encoded_value`, `size_of_encoded_value`, `__builtin_dwarf_cfa`, `__builtin_return_address`, `__builtin_unwind_init`, `__builtin_frob_return_addr`, and `__builtin_eh_return`.

## Integration Points
This file integrates into libgcc only for Xtensa configurations that use the windowed ABI and DWARF unwinding. The configure logic adds `xtensa/t-windowed` for such targets, which is the build-time hook that causes this custom unwinder to be selected instead of the generic one. The code also conditionally emits symbol aliases for shared `USE_LIBUNWIND_EXCEPTIONS` builds, so it participates in the shared-library ABI surface when libgcc is built with GAS symbol versioning.

It also relies on target-specific signal handling integration through `MD_FALLBACK_FRAME_STATE_FOR` and the `signal_frame` / `signal_regs` / `signal_ra` fields in `_Unwind_FrameState`, allowing platform support code to interoperate with the unwinder without encoding all signal-frame recovery logic in generic DWARF tables.

## Risks
The implementation is intentionally specialized and therefore brittle with respect to Xtensa ABI assumptions. The logic that infers `window_size` from the high two bits of the saved return address, the assumption that the save area for `a0-a3` lives below `sp`, and the hard-coded `__builtin_eh_return` assumption of window size 8 all encode architectural conventions directly. If toolchain output, ABI variants, or signal-frame layouts drift, the unwinder can silently recover incorrect caller state.

`extract_cie_info` accepts unknown augmentation sequences only when a `z` prefix supplies a bounded augmentation payload. That mirrors DWARF practice, but it means unfamiliar non-`z` augmentations become fatal phase-1 errors. The custom `_Unwind_Context` also diverges from the generic libgcc structure, so future shared unwinder changes upstream can be missed unless this Xtensa copy is kept in sync manually.

## Test and Build Signals
The strongest build signal is that this file is only meaningful when the Xtensa build selects the windowed custom unwinder, which is controlled by the libgcc configure logic. The `#ifndef __USING_SJLJ_EXCEPTIONS__` guard is another signal: SJLJ builds bypass the file entirely.

At runtime, the observable behaviors worth testing are stack walking across normal windowed frames, unwinding through signal frames, LSDA/personality lookup for EH regions, end-of-stack detection via saved `a0 == 0`, and handler installation via `_Unwind_RaiseException` / `_Unwind_Resume` paths generated from `unwind.inc`. There are no file-local tests here; correctness is inferred from successful exception propagation and backtraces on Xtensa windowed targets.
