# Research: sources/gcc/gcc/custom-sarif-properties/digraphs.cc

## Purpose
`custom-sarif-properties/digraphs.cc` defines the SARIF property key used to label the kind of directed graph stored in a SARIF property bag.

## Important APIs/data structures
- Single exported constant:
  - `custom_sarif_properties::digraphs::digraph::kind`
- Type:
  - `json::string_property`
- Bound string key:
  - `"gcc/digraphs/graph/kind"`

## Control flow
- This file has only static object definition. During initialization, the `kind` descriptor is constructed with its canonical property-name string.

## Dependencies
- Includes `json.h` for property descriptor definitions.
- Includes `custom-sarif-properties/digraphs.h` for the declaration.

## Integration points
- SARIF graph emitters can set this property to distinguish specific graph families, with the header comment indicating `"cfg"` as one expected value.
- This general digraph-level discriminator complements the more specialized CFG property schema in sibling files.

## Risks
- The schema surface is tiny, so any key rename has outsized compatibility impact.
- The file does not enforce allowed values; consumers must interpret the string convention consistently.

## Test/build signals
- Build and link success confirm the extern symbol is defined.
- Functional validation depends on SARIF graph emitters/readers agreeing on the `"gcc/digraphs/graph/kind"` contract.
