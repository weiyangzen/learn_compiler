# Research: sources/gcc/gcc/print-tree.cc

## Purpose

`print-tree.cc` implements GCC's human-readable tree dump machinery. Its main job is to recursively inspect `tree` nodes, print structural metadata and payloads, and provide debug-oriented entry points for declarations, types, expressions, constants, statement lists, SSA names, and vectors of trees.

The file is both a generic introspection utility and a bridge between tree IR and other subsystems such as RTL printing, language hooks, GIMPLE pretty-printing, and source-location remapping.

## Important APIs And Data Structures

- `dump_addr`: shared utility for emitting pointer-like addresses while respecting `flag_dump_noaddr` and `flag_dump_unnumbered`.
- `print_node_brief`: short form that prints code, address, and a small amount of identifying data.
- `indent_to`: newline-plus-indentation helper for long-form recursive output.
- `print_node`: the main recursive tree dumper.
- `print_decl_identifier`: compact identifier formatter with options for origin, user-visible name, unique mangled name, and debug-path remapping.
- Debug surfaces:
  - `debug_tree`, `debug(tree)`, `debug_raw(tree_node)`, `debug_head`, `debug_body`
  - vector variants for `vec<tree, va_gc>`
- `static hash_set<tree> *table`: visited-node set used to avoid repeated deep expansion and cycles.

Important external hooks and data it relies on while printing:

- `lang_hooks.print_decl`, `lang_hooks.print_type`, `lang_hooks.print_identifier`, `lang_hooks.print_xnode`
- `print_rtl` for tree nodes that embed RTL
- `pp_gimple_stmt_1` for `SSA_NAME` defining statements
- global dump flags such as `dump_flags` and `TDF_NOUID`

## Control Flow

- `debug_tree` creates the visited-node table, calls `print_node`, and then tears the table down.
- `print_node` is the core recursive walker:
  - It rejects null nodes, `ERROR_MARK`, and invalid codes early.
  - It short-circuits at deeper indentation for large structures, especially declarations and types, by switching to `print_node_brief`.
  - It consults the visited-node table to avoid re-expanding already-seen nodes.
  - It prints common node identity, type, flags, and location metadata.
  - It then branches by `TREE_CODE_CLASS` and, for constants/exceptional nodes, by exact `TREE_CODE`.
- Major specialized branches inside `print_node`:
  - Declarations: print flags, modes, alignments, source location, context, attributes, abstract origin, initializers, RTL, parameters, and chains.
  - Types: print modes, sizes, alias information, canonical type, attributes, numeric bounds, fields, arg types, context, and related pointer/reference types.
  - Expressions/statements: print operands, special handling for `CALL_EXPR`, `BIND_EXPR`, and memory-reference dependence info.
  - Constants/exceptional nodes: print integer/real/fixed/vector/complex/string/poly-int payloads, tree lists, vectors, constructors, statement lists, blocks, SSA names, OpenMP clauses, optimization/target-option nodes, imported declarations, and `TREE_BINFO`.
- `print_decl_identifier` is a separate non-recursive formatter that composes a location prefix and either a unique assembler-derived name or a shorter printable name.
- The lighter debug entry points either forward into `debug_tree` or use language hooks / generic expression printers for narrower output.

## Dependencies

- Core tree representation and traversal come from `tree.h`, `tree-iterator.h`, and `tree-cfg.h`.
- Language-specific rendering comes from `langhooks.h`.
- RTL interop uses `print-rtl.h`.
- GIMPLE statement printing for `SSA_NAME` definitions comes from `gimple-pretty-print.h`.
- Symbol/layout and target details come from `varasm.h` and `stor-layout.h`.
- Dump configuration and path remapping rely on `dumpfile.h` and `file-prefix-map.h`.
- Source-location expansion uses diagnostics/location infrastructure included transitively through GCC headers.

## Integration Points

- Tree dumps are used broadly by debug helpers, developer diagnostics, and pass dumps that need IR introspection.
- The file delegates language-specific node details to language hooks rather than hard-coding them.
- It calls into RTL printing for decl RTL and incoming RTL, so it sits at an integration boundary between tree and RTL worlds.
- `print_decl_identifier` is suitable for graphing or diagnostic consumers that need a stable concise label rather than a full recursive dump.

## Risks

- `print_node` has a very large switch over GCC node classes and exact codes. New tree forms can become under-reported or misleading if this printer is not updated alongside IR evolution.
- Output quality depends heavily on many global flags and language hooks; misleading dumps are possible if a hook omits key language-specific context.
- Depth limiting and visited-node summarization are necessary for safety, but they also mean the output may intentionally omit detail in recursive or large graphs.
- The file reaches across several subsystems, including RTL and GIMPLE printing, so interface changes in those subsystems can break tree dump fidelity or compilation.

## Test/Build Signals

- The code is full of structural fallbacks and explicit code-class dispatch, which is typical diagnostic infrastructure rather than self-testing logic.
- Debug entry points such as `debug_tree`, `debug_body`, and vector printers are strong manual-test hooks.
- Source-location printing, path remapping, and `TDF_NOUID` handling indicate that dump stability and readability for developers and tools are significant concerns.
- There are no file-local automated tests visible here; confidence comes from broad use in dump/debug workflows and from correctness of the surrounding IR invariants.
