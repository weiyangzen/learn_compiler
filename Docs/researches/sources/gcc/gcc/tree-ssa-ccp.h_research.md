# Research: sources/gcc/gcc/tree-ssa-ccp.h

## Purpose
`tree-ssa-ccp.h` is a narrow public header for the tree-SSA CCP implementation. It exposes the low-level bit-value transfer helpers so other translation units can reuse CCP's partially-known-bits arithmetic without depending on the full pass implementation.

## Important APIs and Data Structures
- `bit_value_binop(...)`
  - Computes result `value` and `mask` for a binary tree operation from two partially known operands.
  - Operates on raw `widest_int` values plus signedness and precision metadata for both operands and the result type.
- `bit_value_unop(...)`
  - Computes result `value` and `mask` for a unary tree operation from one partially known operand.

There are no classes or local structs in this header; it is intentionally just an interface surface for reusable transfer functions.

## Control Flow
This header contains declarations only. The operational flow lives in `tree-ssa-ccp.cc`, where:
1. SSA values are converted into `(value, mask)` pairs.
2. `bit_value_unop` / `bit_value_binop` are invoked for tree codes that support partial evaluation.
3. The resulting mask is interpreted as "zero bits are known, one bits are unknown".
4. The caller decides whether the result stays `CONSTANT` with unknown bits or must degrade to `VARYING`.

## Dependencies
- GCC tree opcode definitions via `enum tree_code`.
- Integer abstraction types `widest_int` and signedness descriptor `signop`.
- The implementation in `tree-ssa-ccp.cc`.

## Integration Points
- `tree-ssa-ccp.cc` both declares static wrappers returning `ccp_prop_value_t` and defines the exported raw helpers declared here.
- Any other file that wants CCP's bit-level arithmetic can include this header without pulling in the full lattice/pass machinery.
- The interface is lower-level than normal GIMPLE folding APIs, which makes it useful for analyses or transforms that already work in terms of precision/signedness-aware integer masks.

## Risks
- The contract is subtle: callers must provide correct result/operand signedness and precision or the computed masks are meaningless.
- The API is intentionally unstructured and pointer-based for performance; misuse can silently produce wrong facts instead of hard failures.
- Because it exposes internal transfer primitives rather than a full abstract domain object, external callers must interpret `value` and `mask` consistently with CCP's convention.

## Test/Build Signals
- The tiny surface area suggests this header exists to share a stable computational primitive, not the pass itself.
- Since the implementation lives in `tree-ssa-ccp.cc`, build breakage here usually indicates signature drift between declaration and implementation rather than algorithmic issues.
