# Research: sources/gcc/gcc/gcse-common.cc

## Purpose
`gcse-common.cc` holds RTL-side helper logic shared by the normal GCSE pass and the post-reload GCSE pass. Its current scope is memory-modification tracking and expression transparency computation for dataflow-style redundancy analysis.

## Important APIs/Data Structures
- `canon_list_insert` canonicalizes a stored destination and records it per basic block.
- `record_last_mem_set_info_common` records that an instruction modifies memory and captures either the call side effect or the concrete stored MEMs.
- `compute_transp` computes transparency of an RTL expression/assignment across basic blocks by clearing bits in a supplied bitmap set.
- Shared structures from `gcse-common.h` are central:
  `modify_pair` stores both the original `MEM` and its canonicalized address, and `gcse_note_stores_info` packages callback context for `note_stores`.

## Control Flow
The workflow is two-stage.

- `record_last_mem_set_info_common` is called while scanning instructions. It records the instruction in `modify_mem_list`, marks the containing basic block in `modify_mem_list_set`, and:
  - if the instruction is a call, marks the block in `blocks_with_calls`
  - otherwise walks stores via `note_stores`, which calls `canon_list_insert`
- `canon_list_insert` strips wrappers like `SUBREG`, `ZERO_EXTRACT`, and `STRICT_LOW_PART`, ignores non-`MEM` destinations, canonicalizes the memory address with `get_addr` and `canon_rtx`, then appends a `modify_pair` to the per-basic-block vector
- `compute_transp` walks an RTL tree recursively, with an explicit tail-recursion-to-iteration transform for the last `e` operand. It:
  - clears transparency for register defs found through DF chains
  - additionally clears transparency for hard registers that may be partially clobbered by calls under any initialized ABI
  - for memory expressions, clears blocks containing calls and then scans canonicalized store lists, using `canon_true_dependence` to decide whether a store kills the queried memory reference
  - skips constants/labels/addresses and descends through composite RTL operands otherwise

## Dependencies
- RTL/dataflow infrastructure: `rtl.h`, `df.h`, `backend.h`
- register and ABI support: `regs.h`, `function-abi.h`
- helpers such as `note_stores`, `canon_rtx`, `get_addr`, `canon_true_dependence`, `BLOCK_FOR_INSN`, and bitmap/vector abstractions from the wider GCC backend

## Integration Points
- Intended to be called from both `gcse.cc` and `postreload-gcse.cc`, as the file comment states.
- Uses DF register-def chains and per-basic-block memory-store summaries as inputs to higher-level GCSE availability/transparency analysis.
- Encodes call clobbering information in a form that later redundancy passes can query cheaply.

## Risks
- Memory-kill precision depends on canonicalization and `canon_true_dependence`; alias-analysis imprecision here directly changes optimization legality.
- The hard-register call-clobber handling is explicitly described in comments as a crude heuristic.
- The per-basic-block vectors, bitmaps, and instruction-to-block mapping must remain consistent; any indexing mismatch would silently corrupt transparency results.

## Test/Build Signals
- The file is backend-facing and mainly validated through GCSE regression behavior rather than standalone tests.
- It has clear negative-path signals in the code structure: non-`MEM` stores are ignored, calls take the coarse clobber path, and read-only MEMs stay transparent.
- Good targeted tests would involve partial hard-register clobbers, aliasing stores, call-heavy basic blocks, and nested RTL expressions requiring deep recursive descent.
