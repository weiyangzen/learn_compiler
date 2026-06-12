# Research: sources/gcc/libgcc/config/xtensa/unwind-dw2-xtensa.h

## Purpose
This header defines the reduced `_Unwind_FrameState` structure used by the Xtensa custom DWARF unwinder. It exists because Xtensa’s register-window unwinding does not need the full generic libgcc frame-state representation; the target-specific unwinder only carries the fields necessary to decode CIE/FDE metadata and recover signal-frame state.

## Important APIs and Data Structures
The only substantive definition is `typedef struct { ... } _Unwind_FrameState;`. Its fields fall into two groups:
- CIE/FDE-derived metadata: `personality`, `retaddr_column`, `fde_encoding`, `lsda_encoding`, `saw_z`, `signal_frame`, and `eh_ptr`.
- Signal-frame recovery state: `signal_regs` and `signal_ra`.

`personality` holds the language personality routine extracted from CIE augmentation data. `retaddr_column` is repurposed by the Xtensa unwinder to represent the window size / return-address recovery column for the caller frame. `fde_encoding` and `lsda_encoding` preserve DWARF pointer encoding rules for subsequent decoding. `saw_z` indicates whether the CIE used the `z` augmentation convention, which determines how the FDE augmentation payload is parsed. `signal_frame`, `signal_regs`, and `signal_ra` let target-specific fallback code describe signal trampolines without needing a full DWARF rule program.

## Control Flow
This header does not execute control flow itself; it shapes the control flow in `unwind-dw2-xtensa.c`. The unwinder zero-initializes `_Unwind_FrameState`, populates its metadata in `extract_cie_info`, may fill signal-related fields via `MD_FALLBACK_FRAME_STATE_FOR`, and then consumes the structure in `uw_update_context_1` / `uw_update_context` to advance to the caller frame.

Because the structure is deliberately smaller than the generic libgcc equivalent, the surrounding unwinder code uses direct field tests rather than interpreting general register rules. The presence or absence of `signal_regs` effectively selects between the signal-frame and normal-frame update paths.

## Dependencies
The type depends on libgcc unwind scalar and function-pointer types such as `_Unwind_Personality_Fn` and `_Unwind_Word`, which must already be visible through headers included before this file. There are no standalone includes here; the file assumes it is imported into the libgcc unwind implementation after core unwind types have been declared.

## Integration Points
The header is included by `sources/gcc/libgcc/config/xtensa/unwind-dw2-xtensa.c`, and its structure definition is part of the contract between that file, `md-unwind-support.h`, and the shared `unwind.inc` machinery. Any target fallback that sets `signal_regs` or `signal_ra` must match this layout exactly.

It also indirectly integrates with DWARF CIE/FDE parsing because the fields mirror the subset of augmentation information that the Xtensa unwinder chooses to retain. That makes it a compact ABI within libgcc’s internal unwinding implementation.

## Risks
The main risk is maintenance drift versus the generic `_Unwind_FrameState` in libgcc. Since this is a stripped-down private copy, upstream additions to unwinder expectations can be missed if Xtensa code later needs new metadata that this structure does not preserve.

There is also a coupling risk around semantic overloading. `retaddr_column` nominally describes a DWARF return-address column, but the Xtensa unwinder uses it to carry window-size information derived from the saved return address. That is efficient but non-obvious, and it makes the structure harder to reason about without reading the corresponding `.c` file.

## Test and Build Signals
This header is purely declarative, so the primary build signal is successful compilation of the Xtensa unwinder. If any required unwind type is missing or renamed, this file will fail at compile time.

At runtime, its correctness is visible only through behaviors in the consumer implementation: successful CIE augmentation parsing, correct LSDA/personality routing, correct identification of signal frames, and correct recovery of caller state when `_Unwind_FrameState` is filled and consumed.
