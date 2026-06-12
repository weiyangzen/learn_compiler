# Research: sources/gcc/libgcc/unwind-dw2.h

## Purpose
This header defines `_Unwind_FrameState`, the symbolic frame-state record produced while decoding DWARF unwind instructions. It is the internal contract between the metadata decoder and context-updating logic.

## Important APIs/Data Structures
- `enum register_rule` classifies how each register is recovered: unsaved, saved at CFA offset, saved in another register, saved by expression, saved by value, architecture extension, or undefined.
- `_Unwind_FrameState::regs` contains per-register recovery rules plus CFA description (`cfa_how`, `cfa_reg`, `cfa_offset`, `cfa_exp`) and the `prev` link used by `DW_CFA_remember_state`.
- Top-level `_Unwind_FrameState` also stores the active PC, personality routine, alignment factors, return-address column, FDE/LSDA encodings, signal-frame bit, and `eh_ptr`.

## Control Flow
- No executable control flow is present here.
- The structure is filled by `extract_cie_info` and the CFA program interpreter, then consumed by `uw_update_context` and the public unwinding state machine.

## Dependencies
- Includes `md-unwind-def.h` for target-specific unwind extensions and register counts.
- Uses `_Unwind_*` scalar types and target register count macros supplied by surrounding unwind headers.

## Integration Points
- Central shared header for `unwind-dw2.c`.
- Target extension storage (`MD_ARCH_FRAME_STATE_T`) makes it the rendezvous point for generic and architecture-specific unwind semantics.

## Risks
- This structure is mutated incrementally while decoding unwind opcodes; layout or initialization mistakes can leak stale register rules between frames.
- The `prev` chain must track remember/restore-state correctly or nested CFA-state restoration breaks.

## Test/Build Signals
- Best validated indirectly through successful interpretation of complex DWARF CFA programs, especially ones using expressions, by-value rules, and remembered states.
