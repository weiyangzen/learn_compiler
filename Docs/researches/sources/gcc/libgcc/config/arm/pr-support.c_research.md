# Research: sources/gcc/libgcc/config/arm/pr-support.c

## Purpose
This file supplies ARM EHABI personality-routine support logic shared by the unwinder. It interprets compact unwind bytecode streams and applies their effects to the virtual register set during exception propagation.

## Important APIs/data structures
- Helper types for exception table entries: `EHT16` and `EHT32`.
- Bytecode reader: `next_unwind_byte`.
- Main interpreter: `__gnu_unwind_execute`.
- Utility: `selfrel_offset31` for decoding 31-bit self-relative pointers.
- Uses `_Unwind_Context`, `__gnu_unwind_state`, `_Unwind_VRS_Get`, `_Unwind_VRS_Set`, and `_Unwind_VRS_Pop`.
- PAC-related pseudo-register handling is wired through `_UVRSC_PAC` when `TARGET_HAVE_PACBTI` is enabled.

## Control flow
- `next_unwind_byte` streams bytes from the packed word-oriented exception descriptor, returning `CODE_FINISH` when the stream ends.
- `__gnu_unwind_execute` loops decoding one opcode at a time and dispatches by high-bit/high-nibble class.
- Core opcode classes adjust VSP, pop masked core registers, copy a core register into SP, or pop register ranges including LR/PC.
- Extended opcodes handle large SP increments, VFP pops in FSTMX/FLDMD formats, PAC restore/authentication setup, iWMMXt register restore, and VFPv3 D16-D31 restores.
- On end-of-stream, the interpreter authenticates PAC state if required, then sets PC from LR if no opcode already restored PC.
- Any reserved/spare/invalid opcode returns `_URC_FAILURE`, causing unwind failure.

## Dependencies
- Includes `unwind.h` and relies on the ARM-specific VRS operations implemented in `unwind-arm.c`.
- Mirrors `selfrel_offset31` logic from `unwind-arm.c`.
- May call weak `__cxa_call_unexpected` via higher-level personality flows using this helper layer.

## Integration points
- Used by the ARM EHABI unwinder and personality routines to execute frame unwind instructions from `.ARM.exidx` / `.ARM.extab`.
- PACBTI support integrates this file with pointer-authenticated ARM targets by treating PAC as pseudo-register state.
- VFP and iWMMXt opcodes integrate directly with the coprocessor save/restore infrastructure in `unwind-arm.c` and `libunwind.S`.

## Risks
- The opcode interpreter is effectively an ABI implementation; unsupported or mis-decoded opcodes will break exception unwinding across entire binaries.
- PAC handling depends on exact sequencing of SP/LR/PAC state, so partial edits can create hard-to-debug security or correctness failures.
- The file assumes register-class helpers behave correctly; contract drift with `unwind-arm.c` would be dangerous.

## Test/build signals
- `#pragma GCC target ("general-regs-only")` signals that this code must avoid accidental FP register use while manipulating unwind state.
- The explicit handling of VFP, WMMX, and PAC opcodes shows broad architectural coverage expected by the ARM unwinder.
- Reserved-opcode failure paths document that correctness is preferred over permissive decoding.
