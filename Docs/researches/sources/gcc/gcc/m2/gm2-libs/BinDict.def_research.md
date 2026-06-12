# Research: sources/gcc/gcc/m2/gm2-libs/BinDict.def

## Purpose
`BinDict` exists to a generic binary dictionary.

## Important APIs/data structures
- Type layer: `Dictionary, Node, Compare, Delete, VisitNode`.
- Procedure/API entry points: `Init`, `Kill`, `PostOrder`, `Insert`, `Get`, `Value`, `Key`.
- Source comments highlight: `Kill` PostOrder - visit each dictionary entry in post order.; `Value` Key - return the key from node..

## Control flow
- The interface is organized in source order around `Init, Kill, PostOrder, Insert, Get, Value, Key`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `Kill, Value` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- Declared module dependencies: `SYSTEM (ADDRESS)`.
- Placement under `gm2-libs` suggests it is a general GNU Modula-2 support module used outside the strict ISO compatibility layer.

## Integration points
- `BinDict` is intended to be imported by peer modules that need the contract declared here without depending on implementation details.
- Its integration edges are visible in the imported types and modules: `SYSTEM (ADDRESS)`.
- External code binds to the interface through `Init, Kill, PostOrder, Insert, Get, Value, Key` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Opaque or underspecified types such as `Dictionary, Node, Compare, Delete, VisitNode` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- Import lists provide an immediate smoke-test hint: if dependent modules such as the imported channel, runtime, or system units fail to build, this interface cannot be compiled or exercised meaningfully.
- A basic regression harness would at minimum compile a client that imports `BinDict` and touches representative entry points such as `Init, Kill, PostOrder, Insert, Get, ...`.
- The presence of low-level attributes, signal hooks, or raw addresses suggests cross-target build and runtime smoke tests are more valuable than pure syntax checks.
