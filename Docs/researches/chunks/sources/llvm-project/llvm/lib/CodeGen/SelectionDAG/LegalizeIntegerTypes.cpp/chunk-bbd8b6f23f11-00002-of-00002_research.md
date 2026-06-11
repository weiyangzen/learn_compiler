## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/LegalizeIntegerTypes.cpp`

This chunk implements integer operand legalization for stackmap/patchpoint-style SelectionDAG nodes by rewriting oversized constant operands into explicit stackmap constant operand pairs.

**Purpose**
- Handles expansion of integer operands when the operand is a `ConstantSDNode`.
- Converts a constant operand into two operands:
  - `StackMaps::ConstantOp` as a target constant tag of type `MVT::i64`
  - the actual constant value as a target constant using the original operand type `Ty`
- Rebuilds the original DAG node with the modified operand list and replaces all original results.

**Important Symbols**
- `DAGTypeLegalizer::ExpandIntOp_PATCHPOINT(SDNode *N, unsigned OpNo)`
  - Legalizes an integer operand of a `PATCHPOINT` node.
  - Requires `OpNo >= 7`, implying operands before index 7 have fixed patchpoint metadata semantics.
- The preceding visible function has identical structure and likely serves a related stackmap node path, but its function name is not visible in this chunk.
- `ConstantSDNode *CN = dyn_cast<ConstantSDNode>(Op)`
  - Only constant operands are supported.
- `CN->getConstantIntValue()->getValue().getActiveBits() < 64`
  - Rejects constants requiring 64 or more active bits.
- `DAG.getTargetConstant(...)`
  - Produces target-specific constants for the rebuilt node.
- `ReplaceValueWith(...)`
  - Replaces every result value of the old node with the corresponding result of the rebuilt node.

**Dependencies**
- SelectionDAG infrastructure:
  - `SDNode`
  - `SDValue`
  - `SDLoc`
  - `EVT`
  - `MVT::i64`
  - `DAG.getNode`
  - `DAG.getTargetConstant`
- LLVM casting/support utilities:
  - `dyn_cast`
  - `SmallVector`
- Stack map encoding constants:
  - `StackMaps::ConstantOp`

**Integration Role**
- This is part of SelectionDAG integer type legalization.
- It preserves the original node opcode and value type list while rewriting the operand layout.
- The rebuilt node keeps all operands except the expanded one unchanged, replacing the expanded operand with the stackmap constant descriptor/value pair.
- Returning an empty `SDValue()` after replacement signals that the node was already handled.

**Risks / Limitations**
- Non-constant operands are explicitly unsupported and return `SDValue()` without transforming the node.
- Constants with `getActiveBits() >= 64` are also unsupported.
- The code contains FIXME references for unsupported cases:
  - non-constant operands
  - large constants
- The two visible implementations duplicate the same transformation logic, which increases maintenance risk if stackmap/patchpoint legalization behavior changes.
- `assert(OpNo >= 7)` protects debug builds only; release behavior depends on callers respecting operand layout.

**Study Notes**
- The key pattern is “copy operands before, replace one operand with encoded pair, copy operands after, rebuild node.”
- `StackMaps::ConstantOp` appears to be an ABI-relevant marker for how patchpoint/stackmap operands are encoded downstream.
- The legality threshold is based on active bits, not source type width.
- The function does not mutate the existing node directly; it creates a new node and redirects all uses.
