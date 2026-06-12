# Research: sources/gcc/gcc/custom-sarif-properties/cfg.cc

## Purpose
`custom-sarif-properties/cfg.cc` defines the concrete SARIF property keys used to attach GCC control-flow-graph metadata to SARIF property bags.

## Important APIs/data structures
- Namespace alias `cfg = custom_sarif_properties::cfg`.
- Constant property objects instantiated from `json` helper types:
  - graph-level: `graph::pass_name`, `graph::pass_number`
  - node-level discriminator: `node::kind`
  - loop-level: `loop::num`, `loop::depth`
  - basic-block metadata: `basic_block::kind`, `basic_block::index`, `basic_block::count`
  - gimple arrays: `basic_block::gimple::phis`, `basic_block::gimple::stmts`
  - rtl arrays: `basic_block::rtl::insns`
  - edge metadata: `edge::flags`, `edge::probability_pc`
- Each object is constructed with a stable string key such as `"gcc/cfg/basic_block/index"`.

## Control flow
- There is no runtime algorithmic control flow beyond static initialization.
- At load time, each namespace-scoped `json::*_property` instance is constructed with its string path constant, making those descriptors available to SARIF-producing code elsewhere.

## Dependencies
- GCC core setup headers plus `json.h`.
- The declarations in `custom-sarif-properties/cfg.h`.

## Integration points
- Other SARIF emission code can include `cfg.h` and use these predeclared property objects instead of hardcoding property names.
- The split between graph, node, loop, basic-block, and edge namespaces gives consumers a shared schema for CFG-specific metadata.

## Risks
- This file is effectively schema; renaming any key breaks compatibility with readers that expect the current paths.
- There is no local validation that the comments about node kinds remain synchronized with actual producers/consumers.
- Static initialization order should remain harmless because these are simple constant-like objects, but it still ties behavior to `json` property constructors.

## Test/build signals
- Build success mainly checks that the declared symbols from `cfg.h` are defined exactly once with matching types.
- Functional validation depends on SARIF-producing tests or consumers verifying that emitted property names match expected schema strings.
