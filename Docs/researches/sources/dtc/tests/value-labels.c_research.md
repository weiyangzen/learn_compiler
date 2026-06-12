# Research: sources/dtc/tests/value-labels.c

## Purpose
This test verifies that labels embedded within property values are emitted as linker-visible symbols pointing at the expected byte offsets inside a compiled device-tree blob. It specifically checks start, middle, and end markers across several properties.

## Important APIs/data structures
- `struct val_label` pairs a symbol name with an expected offset inside a property payload.
- Uses `dlopen`/`dlsym` to inspect symbols in a generated shared object at runtime.
- Uses `fdt_get_property` to obtain the canonical property pointer and length for comparison.

## Control flow
- The test expects one command-line argument: the shared object containing the compiled DT blob.
- It opens the shared object, looks up `dt_blob_start`, validates the blob header, then runs `check_prop_labels` for `prop1`, `prop2`, and `prop3`.
- `check_prop_labels` resolves the property symbol itself and each embedded label symbol, comparing their addresses against the property base or `prop->data + offset`.

## Dependencies
- Depends on `libdl` and libfdt.
- Depends on a build step that produces shared objects with exported label symbols.

## Integration points
- Tests dtc’s code generation and symbol-layout behavior, not just binary DT correctness.
- Bridges compiled binary data with dynamic linker symbol resolution.

## Risks
- Platform-specific shared-library behavior can affect this test.
- It assumes symbols are not stripped and that address arithmetic remains stable across toolchains.

## Test/build signals
- The requirement for a `.so` input shows this is an integration test spanning compiler output and runtime loader behavior.
- Multiple offset patterns, including `-1` as property-end shorthand, give coverage across common label-placement cases.
