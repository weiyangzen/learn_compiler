# Research: sources/dtc/tests/type-preservation.dt.yaml

## Purpose
This YAML file is a typed device-tree specimen used to verify that YAML import/export preserves numeric widths, phandle annotations, string lists, embedded NULs, and nested node structure. It is data rather than executable code, but it encodes the shape that `yamltree.c` is expected to emit or consume faithfully.

## Important APIs/data structures
- Uses YAML tags `!u8`, `!u16`, `!u64`, and `!phandle`.
- Encodes node/property hierarchy as a top-level sequence containing a root mapping.
- Represents scalar cells as nested flow sequences to preserve cell grouping.

## Control flow
- No runtime control flow exists in the file itself.
- Consumers will parse the document from the root sequence to nested node mappings and typed property value sequences.
- The sample mixes plain integers, typed integer arrays, phandles, string arrays, and nested subnodes to stress type inference boundaries.

## Dependencies
- Depends conceptually on libyaml-based tree serialization/deserialization.
- Depends on device-tree conventions for `#address-cells`, `#size-cells`, `reg`, `phandle`, and phandle-with-args layouts.

## Integration points
- Acts as a golden-format input/output for YAML-oriented dtc tests.
- Closely matches the marker and width concepts implemented in `treesource.c` and `yamltree.c`.

## Risks
- YAML type tags are schema-sensitive; different parsers may normalize or reinterpret them differently.
- Embedded NULs in strings are legal here but easy to mishandle in downstream tooling.

## Test/build signals
- The breadth of value types indicates this file is intended for round-trip fidelity testing rather than simple syntax validation.
- Nested phandle and mixed-type arrays signal explicit coverage of nontrivial YAML encoding paths.
