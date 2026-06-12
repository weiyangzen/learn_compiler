# Research: sources/gcc/gcc/print-tree.h

## Purpose

`print-tree.h` declares GCC's public tree-debugging and tree-dumping API. It provides lightweight access to recursive tree dumping, brief printing helpers, declaration-identifier formatting, and several debug overloads for tree nodes and vectors of trees.

This header is interface-focused. The behavior is implemented in `print-tree.cc`, but the header is the point where other GCC subsystems learn what tree-printing services exist.

## Important APIs And Data Structures

- Debug APIs:
  - `debug_tree(tree)`
  - `debug(tree)` and overloads for `tree_node &`, `tree_node *`
  - `debug_raw(...)`
  - `debug_verbose(...)`
  - `debug_head(...)`
  - `debug_body(...)`
  - vector overloads for `vec<tree, va_gc>`
- Printing helpers:
  - `dump_addr(FILE*, const char *, const void *)`
  - `print_node(FILE *, const char *, tree, int, bool brief_for_visited = true)`
  - `print_node_brief(FILE *, const char *, const_tree, int)`
  - `indent_to(FILE *, int)`
- Declaration-identifier formatting:
  - `print_decl_identifier(FILE *, tree, int flags)`
  - flags are `PRINT_DECL_ORIGIN`, `PRINT_DECL_NAME`, `PRINT_DECL_UNIQUE_NAME`, and `PRINT_DECL_REMAP_DEBUG`

The most important data-level contract in this header is the flag set for `print_decl_identifier`, which lets callers choose between source-origin-prefixed names, user-facing names, unique assembler-oriented names, and debug-path remapping.

## Control Flow

- Callers either use the high-level debug wrappers for stderr-oriented inspection or the lower-level `print_node`/`print_node_brief` APIs for controlled `FILE *` output.
- `print_node` is the deep recursive path, while `print_node_brief` is the non-recursive summary form.
- `print_decl_identifier` is an independent formatter used where callers need a compact label rather than a structural dump.
- The `brief_for_visited` default parameter in `print_node` exposes an important control-flow knob for recursion handling in the implementation.

## Dependencies

- The header assumes GCC core types such as `tree`, `const_tree`, `tree_node`, `vec<tree, va_gc>`, and `FILE` are already visible to includers.
- `BUFSIZ` guards are used so some `FILE *`-based declarations are only visible in normal stdio-capable builds.
- No heavy subsystem headers are included directly here; the header relies on prior inclusion of tree/core GCC types by callers.

## Integration Points

- Any GCC pass, debug utility, or diagnostic path that needs tree IR introspection can include this header.
- `print-rtl.cc` includes this header, showing the reverse integration where RTL dumping occasionally needs tree snippets.
- The declaration-identifier API is suitable for graph labels, diagnostics, symbol reporting, and dump file metadata.

## Risks

- The header exposes a broad overload surface, especially for `debug`, `debug_raw`, and vector variants. That is convenient, but it can make overload resolution and include-order requirements easier to get wrong in call sites.
- Because most types are assumed to be known already, the interface is fragile to missing prerequisite includes.
- `debug_verbose` is declared here, but its implementation is not visible in this file; users need to rely on the linked implementation set being complete.
- Conditional `BUFSIZ` declarations mean the visible API can differ across unusual build environments.

## Test/Build Signals

- The presence of many `debug*` entry points indicates the primary validation model is developer inspection and dump-driven debugging.
- `BUFSIZ` guards and reliance on external type visibility are build signals that inclusion context matters.
- The header is stable, small, and interface-centric; most behavioral risk lies in implementation/output compatibility rather than in header-local logic.
