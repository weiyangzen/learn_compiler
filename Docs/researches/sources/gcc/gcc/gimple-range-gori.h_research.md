# Research: sources/gcc/gcc/gimple-range-gori.h

## Purpose
This header declares the GORI layer, GCC's "Generates Outgoing Range Information" subsystem. GORI answers which SSA names can have their ranges refined on outgoing edges of a basic block, what same-block dependency chains connect those names, and how to recompute or back-solve operand ranges from branch outcomes.

## Important APIs/Data Structures
`range_def_chain` is the base dependency-tracking structure. It records up to two direct dependencies (`depend1`, `depend2`), computes full def-chain bitmaps, tracks imported names that originate outside the defining block, and exposes `in_chain_p`, `chain_import_p`, `register_dependency`, and dump helpers.

`gori_map` extends `range_def_chain` with per-basic-block export and import bitmaps. Its key APIs are `exports`, `exports_and_deps`, `imports`, `is_export_p`, `is_import_p`, and `set_range_invariant`. This is the static map from blocks to candidate edge-sensitive SSA names.

`gori_compute` derives from `gimple_outgoing_range`. It is the executable reasoning engine with APIs `edge_range_p(vrange &, edge, tree, range_query &)`, `has_edge_range_p`, `compute_operand_range`, and `dump`. It also exposes the free helpers `gori_on_edge` and `gori_name_on_edge`.

The header additionally defines the `gori_export_iterator` abstraction and iteration macros for imports, exports, and exports-plus-dependencies.

## Control Flow
The intended usage is two-stage. First, `gori_map` lazily determines whether a block's terminating condition or switch can constrain certain SSA names and caches that static answer. Second, `gori_compute` takes a specific edge and name, derives the branch-result range, and walks backward through supported defining statements to compute the constrained operand range.

## Dependencies
GORI depends on the edge-range base class from `gimple-range-edge.h`, on the generic fold/range-op layer for inverse computations, and on ranger's `range_query` abstraction for fetching the current known operand ranges. It is tightly coupled to SSA versioning and CFG structure.

## Integration Points
`ranger_cache` uses `gori_map` and `gori_compute` to decide whether a name is edge-sensitive at all and to refine edge and block-entry values. `fur_source` and range folding also use GORI to register dependencies and to derive edge relations for boolean exports.

## Risks
The API surface already hints at complexity control. `has_edge_range_p` distinguishes static exports from names that are only recomputable through their dependencies, and the implementation exposes a recompute-depth limit. That means precision is intentionally bounded to avoid exponential work.

Imports versus exports are also subtle. A name can be in an export def chain while still requiring an imported on-entry value to compute its edge result. Clients that ignore `imports()` and only look at direct exports would miss this dependency.

## Test/Build Signals
This header is the public declaration point for GORI and is consumed by cache and fold code. The iterator macros and explicit dump support indicate that debugging and regression testing happen through integration and textual dumps rather than through isolated tests of the header itself.
