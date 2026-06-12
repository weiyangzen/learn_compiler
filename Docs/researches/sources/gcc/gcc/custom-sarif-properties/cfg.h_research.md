# Research: sources/gcc/gcc/custom-sarif-properties/cfg.h

## Purpose
`custom-sarif-properties/cfg.h` declares the SARIF property descriptors GCC uses for control-flow-graph annotations.

## Important APIs/data structures
- Namespace hierarchy `custom_sarif_properties::cfg`.
- Declared property descriptors:
  - `graph::pass_name`, `graph::pass_number`
  - `loop::num`, `loop::depth`
  - `basic_block::kind`, `basic_block::index`, `basic_block::count`
  - `basic_block::gimple::phis`, `basic_block::gimple::stmts`
  - `basic_block::rtl::insns`
  - `node::kind`
  - `edge::flags`, `edge::probability_pc`
- Property descriptor types come from `json.h`:
  - `json::string_property`
  - `json::integer_property`
  - `json::array_of_string_property`

## Control flow
- The header itself contains no executable control flow.
- It documents the intended semantic partitioning of CFG annotations:
  - graph-wide pass identity
  - node kind tagging
  - loop metadata
  - basic-block textual/profile content
  - edge flags and probability

## Dependencies
- Requires the `json` property descriptor types to be visible to compile correctly.
- Definitions live in the matching implementation file `cfg.cc`.

## Integration points
- Consumer and producer code can share this header to avoid duplicating SARIF property-name literals.
- The namespace structure creates a lightweight schema boundary for GCC CFG SARIF extensions.

## Risks
- Because the file is declaration-only, schema drift can happen if comments, producers, and `cfg.cc` definitions diverge.
- Any change in property types or names is an ABI/source-compatibility change for internal SARIF-producing code.

## Test/build signals
- Link-time resolution of all declared extern property objects is the main build signal.
- Any SARIF golden tests that inspect GCC CFG properties would indirectly validate this contract.
