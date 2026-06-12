# Research: sources/dtc/yamltree.c

## Purpose
This file serializes dtc’s internal device-tree representation into YAML. It maps typed property markers into YAML scalars and tagged flow sequences, preserving integer widths, boolean properties, strings, phandles, and nested node structure.

## Important APIs/data structures
- Public entry point: `dt_to_yaml(FILE *f, struct dt_info *dti)`.
- Core helpers: `yaml_propval_int`, `yaml_propval_string`, `yaml_propval`, and `yaml_tree`.
- Uses libyaml emitter/event types `yaml_emitter_t` and `yaml_event_t`.
- Consumes dtc marker metadata such as `TYPE_UINT8/16/32/64`, `TYPE_STRING`, and `REF_PHANDLE`.

## Control flow
- `dt_to_yaml()` initializes a YAML emitter, starts stream/document/sequence events, emits the tree, then closes everything.
- `yaml_tree()` recursively emits each node as a mapping of properties and child-node mappings.
- `yaml_propval()` emits property names first, then chooses scalar `true` for boolean properties or a flow sequence for typed payloads.
- Integer emitters attach width-specific tags and convert 32-bit cells marked as `REF_PHANDLE` into `!phandle` scalars.

## Dependencies
- Depends on libyaml and dtc internal structures from `dtc.h`.
- Depends on endian helpers `dtb_ld16/32/64` and marker iteration macros.

## Integration points
- This is the YAML-side counterpart to `treesource.c` type/marker logic.
- The emitted format aligns with typed samples like `type-preservation.dt.yaml`.

## Risks
- The code asserts ASCII-only strings before emission, so non-ASCII payloads would fail rather than degrade gracefully.
- It assumes marker coverage exists for every non-empty property and dies if markers are missing.
- YAML emitter failures are fatal through `die()`.

## Test/build signals
- Width tags and `!phandle` support show the goal is semantic fidelity, not just human readability.
- Recursive mapping/sequence emission indicates this path is intended for full-tree round-tripping.
