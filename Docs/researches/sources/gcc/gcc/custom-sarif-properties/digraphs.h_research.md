# Research: sources/gcc/gcc/custom-sarif-properties/digraphs.h

## Purpose
`custom-sarif-properties/digraphs.h` declares the SARIF property descriptor for general digraph-kind tagging.

## Important APIs/data structures
- Namespace `custom_sarif_properties::digraphs::digraph`.
- One extern descriptor:
  - `kind` of type `json::string_property`
- The comment documents its role as a hint about what node and edge schemas to expect, with `"cfg"` noted as a value.

## Control flow
- No executable control flow is present.
- The header serves as a schema declaration point shared by SARIF emitters and the implementation file.

## Dependencies
- Requires `json` property descriptor definitions.
- Implemented in `digraphs.cc`.

## Integration points
- Designed to sit above more specialized graph schemas, allowing one SARIF artifact to advertise which GCC graph family it contains.
- Likely consumed alongside `cfg.h` or future graph-specific property headers.

## Risks
- Minimal declarations mean low implementation complexity, but also no guardrails around allowed string values.
- Any consumer relying on exact property spelling is tightly coupled to this declaration/definition pair.

## Test/build signals
- Link success against `digraphs.cc` is the immediate build signal.
- End-to-end SARIF tests would be needed to verify the property is actually emitted and interpreted correctly.
