# Research: sources/gcc/gcc/treestruct.def

## Purpose
This file is a declarative inventory of GCC tree structure tags. It does not contain executable code; instead it defines the canonical `TS_*` sequence used to distinguish members of `union tree_node` and to drive tree metadata generation.

## Important APIs/Data Structures
The only interface is the include-time macro contract `DEFTREESTRUCT(enumeration value, printable name)`. Consumers redefine that macro before including this file to generate enums, name tables, or containment metadata. The data itself is the ordered list of structure tags such as `TS_BASE`, `TS_TYPED`, `TS_DECL_COMMON`, `TS_SSA_NAME`, and `TS_OMP_CLAUSE`.

## Control Flow
There is no runtime control flow. Build-time control is entirely in the including file: it defines `DEFTREESTRUCT`, includes this file, and receives one expansion per line in source order. That order matters because downstream enum values and parallel lookup tables depend on it staying stable.

## Dependencies
The file depends on external macro definition by its includer. Its comments explicitly tie the entries to `union tree_node`, garbage collection tagging, and the `tree_contains_struct` array maintained elsewhere in GCC.

## Integration Points
This file integrates with GCC's tree representation layer, especially enum generation for tree structure classes and GC metadata describing which tree variants contain which substructures. Any code that pattern-matches on tree structure classes indirectly depends on the stability of this list.

## Risks
Because the file is table-driven, mistakes are structural rather than local. Reordering, deleting, or mismatching tags against `union tree_node` can silently corrupt enum identity, GC traversal, or tree containment tables. Adding a new structure without updating consumers would create inconsistencies that are hard to diagnose.

## Test/Build Signals
The main signal is successful compilation of all generated users of `DEFTREESTRUCT`. There are no local selftests here, so regressions would usually surface as compile failures, GC metadata mismatches, or later tree-walking bugs in checked builds.
