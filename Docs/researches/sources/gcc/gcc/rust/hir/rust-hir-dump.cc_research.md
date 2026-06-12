# Research: sources/gcc/gcc/rust/hir/rust-hir-dump.cc

## Purpose
Implements a structured pretty-printer for the Rust HIR. It walks the full HIR tree and emits an indented textual dump used for debugging, inspection, and likely golden-output style verification of lowering results.

## Important APIs/Data Structures
- `Dump::debug(FullVisitable&)`: static convenience entry point that dumps any HIR node to `stderr`.
- `Dump::go(HIR::Crate&)`: starts a full crate dump.
- Formatting primitives:
  - `put`, `begin`, `end`, `begin_field`, `end_field`, `put_field`;
  - static `delims[2][2]` for curly/square delimiters.
- Traversal helpers:
  - `visit_field(...)` for singular nodes or nullable `unique_ptr`s;
  - `visit_collection(...)` overloads for vectors of owned nodes and vectors of values;
  - `do_*` helpers such as `do_mappings`, `do_expr`, `do_item`, `do_matcharm`, `do_typepathsegment`, `do_qualifiedpathtype`, and many more.
- Local helper `BoundPolarityString(BoundPolarity)` serializes trait-bound polarity values.

## Control Flow
- `debug(...)` constructs a temporary `Dump` on `std::cerr` and invokes virtual visitation on the target node.
- `go(crate)` emits a top-level `Crate [...]` block, dumping inner attrs, mappings, and the item collection.
- `put(...)` is the formatting core:
  - honors beginning-of-line indentation;
  - re-indents multi-line text;
  - optionally appends a newline and updates `beg_of_line`.
- `begin/end` manage indentation depth around HIR node records.
- `visit_collection` and `visit_field` normalize empty/null handling, emitting `empty`, `NULL`, or `none`-style placeholders instead of skipping missing data.
- The numerous `do_*` helpers capture common field subsets for related node families:
  - `do_item` delegates through `do_stmt`;
  - `do_vis_item` extends item dumping with visibility;
  - `do_expr` adds mappings plus outer attrs;
  - specialized helpers then append node-specific fields.
- Visitor methods elsewhere in the file call these helpers to dump every concrete node kind declared in `rust-hir-dump.h`.

## Dependencies
- Includes the full HIR surface: items, paths, types, expressions, and crate wrappers.
- Uses `rust-attribute-values.h`, `rust-abi.h`, and `LangItem` stringification helpers to serialize frontend-specific enums and attributes.
- Depends on `rust-dump.h` for `Indent`.
- Requires `rust-system.h` and standard streams for output.

## Integration Points
- Consumes the same `FullVisitable` / `HIRFullVisitor` interfaces implemented across HIR tree nodes.
- Reflects `Analysis::NodeMapping` via `mappings.as_string()`, making map metadata visible during debugging.
- Used after lowering and before or during later analysis phases to inspect normalized HIR structure, including desugared forms such as match arms and qualified paths.
- Attribute mixins `WithInnerAttrs` and outer-attribute vectors are surfaced directly, tying this dumper to the storage choices in tree headers.

## Risks
- The file is very large and visitor-heavy; coverage gaps are easy when new HIR node types are added but visitor implementations are not.
- Output strings are hand-assembled and not schema-stable, so downstream tooling should not parse them as a strict interface.
- Null handling is inconsistent in naming (`NULL`, `none`, `empty`), which is acceptable for humans but brittle for snapshot tests if conventions change.
- Some helpers contain comments like `FIXME` or ad hoc special cases, such as incomplete handling of trait-item outer attrs or path formatting nuances.

## Test/Build Signals
- The dump format comment at the top documents expected shape, providing a natural baseline for textual regression tests.
- The breadth of helper methods and visitor declarations implies compile-time coverage: adding a new HIR node often requires both header and implementation updates.
- Mapping, attribute, and visibility fields are all emitted, so dump-based tests can catch subtle lowering regressions that do not crash compilation.
- Because `debug(...)` writes to `stderr`, debugger and ad hoc developer workflows are a primary usage signal rather than production output.
