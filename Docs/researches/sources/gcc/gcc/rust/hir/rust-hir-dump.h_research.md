# Research: sources/gcc/gcc/rust/hir/rust-hir-dump.h

## Purpose
Declares the `HIR::Dump` full-tree visitor that pretty-prints Rust HIR nodes. It is the interface and visitor coverage map for the HIR dumping subsystem.

## Important APIs/Data Structures
- `class Dump : public HIRFullVisitor`
- Public API:
  - `static void debug(FullVisitable&)`
  - `Dump(std::ostream&)`
  - `void go(HIR::Crate&)`
- Private formatting state:
  - `bool beg_of_line`
  - `Indent indentation`
  - `std::ostream& stream`
  - `enum delim { CURLY, SQUARE }`
  - `static std::string delims[2][2]`
- Private traversal helpers:
  - `visit_collection` templates for owned/value vectors;
  - `visit_field` overloads;
  - `put_field`, `do_*` helper family for reusable node fragments.
- The header declares a very broad set of `visit(...) override` methods spanning attributes, paths, expressions, items, patterns, statements, bounds, and types.

## Control Flow
- The class is meant to be driven through `go(crate)` for a whole-crate dump or `debug(node)` for arbitrary single-node inspection.
- Internal control flow is organized around:
  - formatting primitives;
  - `do_*` shared serializers for node families;
  - visitor overrides for concrete node types.
- The large override list doubles as a completeness checklist for full HIR traversal.

## Dependencies
- Includes full HIR expression/item/visitor headers plus `rust-hir-full.h` and `rust-dump.h`.
- Needs AST attribute definitions because dump output exposes raw outer and inner attributes.

## Integration Points
- Hooks into the `HIRFullVisitor` interface implemented by concrete HIR nodes across the tree.
- Serves frontend debugging, lowering validation, and potentially test fixtures that compare textual dumps.
- The helper declarations reference many HIR abstractions directly, making this header a central consumer of the tree API surface.

## Risks
- Every new HIR node kind requires explicit declaration and implementation work here; omissions can silently reduce dump coverage until a build error or missing output exposes them.
- Because the header exposes private helper names for many subdomains, refactors in the HIR tree can force wide synchronized changes.
- Template helpers defined in the header must stay consistent with implementation expectations in the `.cc` file.

## Test/Build Signals
- Strong build signal: override mismatches or missing visitor declarations surface during compilation when HIR visitor interfaces evolve.
- Runtime/debug signal: if a node accepts `HIRFullVisitor` but has no meaningful `visit(...)` implementation, dump output becomes incomplete or misleading.
- The class’s exhaustive override list indicates dump coverage is intended to track the entire HIR surface, which is useful for regression testing after lowering changes.
