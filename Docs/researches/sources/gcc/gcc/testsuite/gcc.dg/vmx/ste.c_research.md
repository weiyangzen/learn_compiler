# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ste.c

## Purpose
This test checks `vec_ste`, the store-element builtin, across byte, halfword, word, and float vectors. It ensures a selected lane is written to the addressed scalar slot.

## Important APIs/data structures
- Destination arrays `svuc`, `svsc`, `svus`, `svss`, `svui`, `svsi`, and `svf` are aligned and zero-initialized.
- `vec_ste` is called with byte offsets computed from lane index times element width.
- `check_arrays()` verifies only the touched scalar slots.

## Control flow
- `test()` creates source vectors with simple monotonic lane values.
- It issues one `vec_ste` per source vector to a specific destination element.
- `check_arrays()` asserts the expected stored values at indices `9`, `14`, `7`, `1`, `3`, `2`, and `0`.

## Dependencies
- VMX support for element store operations.
- `harness.h` for `check`.

## Integration points
- Focuses on partial-vector memory effects rather than full-vector stores.
- Helps catch offset calculation or lane selection bugs in builtin lowering.

## Risks
- Only one lane per type is sampled.
- The untouched parts of the arrays are not validated, so accidental extra stores would be missed if they did not affect the checked slots.

## Test/build signals
- Runtime scalar checks on the selected destination elements after `vec_ste`.
