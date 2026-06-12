# Research: sources/gcc/libgcc/unwind-dw2.c

## Purpose
This is libgcc’s main DWARF2 unwinder. It defines the unwind context representation, decodes CIE/FDE metadata, computes caller register locations and values, and instantiates the generic `_Unwind_*` API by including `unwind.inc`.

## Important APIs/Data Structures
- `struct _Unwind_Context` stores saved-register references/values, CFA, return address, LSDA, and base addresses.
- `_Unwind_FrameState` from `unwind-dw2.h` carries symbolic unwind rules.
- Core helpers include `_Unwind_Get/SetGR`, `_Unwind_Get/SetIP`, `_Unwind_GetCFA`, `extract_cie_info`, `execute_stack_op`, `execute_cfa_program`, `uw_frame_state_for`, `uw_update_context`, `uw_init_context_1`, `uw_install_context_1`, and `uw_identify_context`.
- Includes `unwind.inc` to provide `_Unwind_RaiseException`, `_Unwind_ForcedUnwind`, `_Unwind_Resume`, `_Unwind_Backtrace`, and related API entry points.

## Control Flow
- `uw_frame_state_for` is the metadata entry point: it finds the FDE for the current return address, decodes the CIE augmentation, runs CFA programs for the CIE and the active FDE prefix, and records LSDA/argument size metadata.
- `uw_update_context_1` resolves the symbolic frame rules into the caller’s concrete CFA and register save locations or by-value contents.
- `uw_update_context` then computes the caller’s return address and signal-frame state.
- `uw_init_context_1` synthesizes a top-of-stack unwind context using compiler builtins and the current frame’s unwind metadata.
- `uw_install_context` writes restored register values back into the current frame and transfers control to the landing pad with `__builtin_eh_return`.

## Dependencies
- Depends on `unwind-dw2-fde.h` for FDE discovery, `unwind-pe.h` for encoded-pointer decoding, `md-unwind-support.h`/`md-unwind-def.h` for target hooks, and `gthr.h` for once-initialized register-size setup.

## Integration Points
- Consumes `struct dwarf_eh_bases` from `_Unwind_Find_FDE`.
- Hosts the generic unwind state machine by including `unwind.inc`.
- Exports alias symbols in libunwind-interoperable shared builds.

## Risks
- This file sits at the center of correctness: mistakes in CFA decoding, by-value register handling, or install-context copying directly break exception propagation.
- Target hooks (`MD_*`, `DWARF_*`) heavily parameterize behavior; unsupported target quirks usually surface here first.
- The stack-expression interpreter uses fixed local storage and many assertions, so malformed or unexpected unwind programs can fail hard.

## Test/Build Signals
- Strong signals are DWARF exception, forced-unwind, signal-frame, and backtrace test coverage across multiple targets.
- Build output varies with SJLJ/SEH exclusions, target register models, and optional SystemTap probe support.
