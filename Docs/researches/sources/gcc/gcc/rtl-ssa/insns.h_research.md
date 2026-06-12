# Research: sources/gcc/gcc/rtl-ssa/insns.h

## Purpose
- Declares the instruction-level abstraction for RTL SSA, including note types, instruction ordering, mixed debug/nondebug traversal, and instruction-range utilities.

## Important APIs/Data Structures
- `insn_note_kind`, `insn_note`, and `insn_call_clobbers_note`: extensible note system attached to `insn_info`.
- `insn_info`: central per-instruction record covering RTL identity, artificial/head/end/phi status, defs/uses, debug state, cached cost, movement order, and auxiliary notes.
- `order_node`: private note subtype used when adjacent instructions share the same program point and need secondary ordering via a splay tree.
- Iterator aliases for all instructions and nondebug-only instruction streams.
- `insn_range_info`: inclusive instruction interval with helpers for containment, clamping, singleton extraction, and subrange checks.

## Control Flow
- The header specifies the conceptual instruction execution model:
- uses happen first,
- then optional call clobbers implied by ABI notes,
- then explicit defs.
- It also defines the canonical list structure for all instructions in reverse postorder while allowing O(1) skipping over debug instructions.
- `insn_range_info` is the structural type used by movement and placement code to carry legal insertion ranges.

## Dependencies
- Depends on `bb_info`, `ebb_info`, access-array types, pretty printers, and GCC RTL/core utility types.
- Uses generic list and splay-tree helpers for both note ordering and iterator support.

## Integration Points
- `blocks.*` populates `insn_info` instances for head/end/phi/real instructions.
- `changes.*` consumes its order, range, note, and access APIs to move or replace instructions safely.
- `insn-utils.h` is a thin convenience layer directly over `insn_info` ordering.

## Risks
- `insn_info` packs many responsibilities into one compact record; changes to note layout, point handling, or debug-list encoding can have wide blast radius.
- Artificial instructions share the same type as real instructions, which simplifies traversal but means consumers must check `is_real`, `is_phi`, `is_bb_head`, and `is_bb_end` carefully.
- Program points are not codegen-stable because debug instructions influence them, so analyses must rely on semantic ordering rather than raw point values for optimization decisions.

## Test/Build Signals
- The file exposes print/dump hooks and many accessors designed for invariant-aware use rather than raw field access.
- Because it defines the public ordering and traversal contract, compile failures or iterator misuse in the rest of RTL SSA will surface quickly against this header.
