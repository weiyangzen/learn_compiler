# Research: sources/gcc/gcc/rtl-ssa/blocks.h

## Purpose
- Declares the persistent block- and EBB-level containers used by RTL SSA.
- Defines the traversal surface for basic blocks, extended basic blocks, phi instructions, and per-EBB call-clobber summaries.

## Important APIs/Data Structures
- `bb_info`: wraps a `basic_block`, tracks reverse-postorder neighbors, owning EBB, and artificial head/end instructions.
- `ebb_call_clobbers_info`: per-ABI splay-tree wrapper for instructions whose call effects are represented as implicit ABI clobbers.
- `ebb_info`: groups blocks into an extended basic block, owns phi nodes, the synthetic phi instruction, and EBB-wide call-clobber lists.
- Iterator aliases: `bb_iterator`, `reverse_bb_iterator`, `ebb_iterator`, `reverse_ebb_iterator`, and `ebb_call_clobbers_iterator`.
- Printing API: `pp_bb`, `pp_ebb_call_clobbers`, `pp_ebb`, plus matching `dump`/`debug` declarations.

## Control Flow
- The file is mostly interface, but it defines the conceptual execution order:
- A `bb_info` executes its head artificial instruction, then real instructions, then its end artificial instruction.
- An `ebb_info` precedes its member blocks with a separate phi instruction whose phi-node order is intentionally insignificant.
- Reverse-postorder linked lists are the canonical traversal mechanism for both blocks and EBBs, which mutation code can update more cheaply than recomputing integer positions.

## Dependencies
- Depends on the instruction-level iterator types from `insns.h` and phi/access types from `accesses.h`.
- Uses GCC types such as `basic_block`, `predefined_function_abi`, `pretty_printer`, `iterator_range`, and the generic list/splay-tree helpers.

## Integration Points
- `function_info` owns and populates these objects during SSA construction.
- `insns.cc` and `changes.cc` rely on `bb_info` and `ebb_info` to keep instruction movement inside valid block/EBB boundaries.
- Call-clobber summaries bridge block structure with the implicit call-clobber note mechanism declared in `insns.h`.

## Risks
- The classes are intentionally compact and expose only narrow mutators to `function_info`; any external code that bypasses those mutators would likely violate list integrity.
- EBB membership is a semantic choice, not just a CFG fact, so consumers must not assume that CFG single-entry regions always map one-to-one to `ebb_info`.
- Artificial head/end/phi instructions are required to exist even when empty; code that assumes null means “no synthetic state” will mis-handle blocks.

## Test/Build Signals
- The dedicated pretty-printer and dump declarations indicate that these structures are meant to be inspected directly in debugging and checking workflows.
- Their API is exercised transitively by any pass that constructs or mutates `function_info`.
- The comments emphasize cheap updates after trivial CFG manipulations, which suggests this interface is part of the expected maintenance surface after transformations.
