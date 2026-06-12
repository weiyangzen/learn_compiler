# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/st.c

## Purpose
This file validates `vec_st` stores for the core VMX vector families by writing vectors into aligned scalar arrays and checking memory contents lane by lane.

## Important APIs/data structures
- Aligned destination arrays cover bytes, halfwords, words, booleans, pixels, and floats: `svuc`, `svsc`, `svbc`, `svus`, `svss`, `svbs`, `svp`, `svui`, `svsi`, `svbi`, `svf`.
- `test()` constructs one source vector per destination family.
- `check_arrays()` walks the arrays and verifies each scalar element.

## Control flow
- `test()` issues one `vec_st` per source vector with offset `0`.
- It calls `check_arrays()` afterward.
- The checker uses three loops sized to byte, halfword, and word/floating layouts.

## Dependencies
- Depends on VMX store builtins and vector literals.
- Uses `harness.h` for assertions.

## Integration points
- Tests memory write lowering for multiple vector element types using one consistent pattern.
- The boolean and pixel cases are especially useful because their scalar memory encodings differ from plain signed/unsigned integer vectors.

## Risks
- Only fully aligned, whole-vector stores are checked.
- The test cannot distinguish a store-lowering bug from a vector literal layout bug without further debugging.

## Test/build signals
- Runtime array-content verification via `check_arrays()`.
- Strong signal comes from exact scalar element matches after `vec_st`.
