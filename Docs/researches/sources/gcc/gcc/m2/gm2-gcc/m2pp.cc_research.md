# Research: sources/gcc/gcc/m2/gm2-gcc/m2pp.cc

## Purpose
`m2pp.cc` is the GNU Modula-2 pretty-printer for GCC trees and gimple-like statement trees. It reconstructs a Modula-2-flavored textual view of functions, expressions, statements, blocks, and types for debugging and dump-file generation before and after genericization.

## Important APIs/data structures
- Exported dump API: `m2pp_CreateDumpGimple`, `m2pp_dump_gimple`, `m2pp_CloseDumpGimple`, `m2pp_DumpGimpleFd`.
- Interactive maintainer/debugger entry points in `namespace modula2`: `pf`, `pe`, `pt`, `ptl`, `pv`, `ptcl`, `ps`.
- `m2pp_dump_kind` selects stdout, pre-genericize, post-genericize, or fd output.
- `pretty` tracks formatter state: target output, indentation, pending space/indent, section flags (`in_vars`, `in_types`), current block, and a `bits` option.
- `stack` plus `push`/`pop`/`begin_printed` prevent recursive type printing from looping on self-referential structures.
- `m2pp_output_file[]` holds the active `FILE *` per dump kind.

## Control flow
- `m2pp_CreateDumpGimple` initializes stdout plus per-kind dump files derived from a filename template and writes a banner string.
- `m2pp_dump_gimple` gates output on `M2Options_GetDumpGimple()` and `M2LangDump_IsDumpRequiredTree`.
- `m2pp_dump_gimple_pretty` builds a `pretty` state and dispatches by top-level tree kind:
  - `TRANSLATION_UNIT_DECL` -> `m2pp_translation`
  - `BLOCK` -> `m2pp_module_block`
  - `FUNCTION_DECL` -> `m2pp_function`
  - otherwise -> `m2pp_statement_sequence`
- Expression rendering is centered on `m2pp_expression` and `m2pp_simple_expression`, which switch on `TREE_CODE` and route to helpers for constants, calls, arithmetic, casts, addresses, records, arrays, complex numbers, and GCC-specific nodes.
- Statement rendering is centered on `m2pp_statement`, which maps GCC statement nodes to Modula-2-like output for conditionals, gotos, labels, binds, try/catch/finally, returns, decls, asm, and assignments.
- Type rendering is split between `m2pp_type`, `m2pp_simple_type`, and specialized helpers for enums, arrays, sets, records, unions, pointers, and low-level integer metadata.
- `m2pp_DumpGimpleFd` currently bypasses pretty-printing and falls back to `print_node`, with the earlier pretty path compiled out under `#if 0`.

## Dependencies
- Depends directly on GCC tree infrastructure through `gcc-consolidation.h`, `../m2-tree.h`, and `../gm2-lang.h`.
- Uses Modula-2 frontend helpers from `m2tree`, `m2expr`, `m2type`, `m2decl`, `m2options`, and `m2langdump`.
- Uses GCC tree iteration helpers such as `FOR_EACH_CONSTRUCTOR_ELT`, `FOR_EACH_CALL_EXPR_ARG`, `tree_stmt_iterator`, and `expand_location`.

## Integration points
- `m2statement.cc` calls `m2pp_dump_gimple` before and after `gm2_genericize`, so this file is part of the statement-builder debug pipeline.
- The debugger-facing `pf`/`pe`/`pt`/`ps` helpers make it a maintainer tool during live GCC debugging sessions.
- Dump enablement is controlled by frontend options and dump filtering, so it participates in diagnostic and trace infrastructure rather than code generation.

## Risks
- Reconstruction is heuristic. Several comments note that Modula-2 output is approximate, especially for gimplified control flow, `IF_STMT`, handlers, and cleanup nodes.
- `m2pp_integer_cst` prints only `TREE_INT_CST_LOW`, which risks truncation or misleading output for wide integers.
- Real constants are not fully rendered: `m2pp_real_cst` emits `<unknown real>`.
- `m2pp_DumpGimpleFd` no longer uses the pretty-printer path, so fd dumps differ materially from file/stdout dumps.
- Recursive and cyclic tree shapes are guarded only in type-printing flows that call `push`/`begin_printed`; unexpected node shapes can still degrade output quality.

## Test/build signals
- No self-tests live in this file.
- Build signals are indirect: this file must compile against GCC tree APIs and current Modula-2 helper modules.
- Runtime validation mostly comes from successful dump generation during frontend compilation and from maintainer use in debugger sessions.
