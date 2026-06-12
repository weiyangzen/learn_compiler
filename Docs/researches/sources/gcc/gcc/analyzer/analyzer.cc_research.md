# Research: sources/gcc/gcc/analyzer/analyzer.cc

## Purpose
Despite the generic filename, this file is a utility collection for analyzer diagnostics and checker helpers. It reconstructs user-facing expressions from GIMPLE/SSA form, formats debug JSON, classifies special calls, and builds diagnostic label text.

## Important APIs/Data Structures
- Expression/statement helpers:
  - `printable_expr_p`
  - `get_stmt_location`
  - `fixup_tree_for_diagnostic`
  - `get_diagnostic_tree_for_gassign`
- JSON/debug helpers:
  - `tree_to_json`
  - `diagnostic_event_id_to_json`
  - `bit_offset_to_json`
  - `byte_offset_to_json`
- Call classification helpers:
  - `is_special_named_call_p`
  - `is_named_call_p`
  - `is_std_function_p`
  - `is_std_named_call_p`
  - `is_cxa_throw_p`, `is_cxa_rethrow_p`, `is_cxa_end_catch_p`
  - `get_user_facing_name`
- Misc:
  - `get_ssa_default_def`
  - `make_label_text`, `make_label_text_n`

## Control Flow
- Diagnostic tree reconstruction walks SSA definitions recursively, rebuilding expression trees from `GIMPLE_ASSIGN` and `GIMPLE_CALL` while using a visited set to avoid nontermination.
- `get_stmt_location` patches missing statement locations, especially clobbers, by falling back to function end locations.
- Call-name helpers first resolve `fndecl`, then compare against plain or `std::`-qualified names while stripping leading underscores for user-facing matching when appropriate.
- Label builders clone the global diagnostic printer, optionally disable color, format translated text, and return owned `label_text`.

## Dependencies
- Heavy use of GCC GIMPLE, tree, pretty-print, diagnostic-path, and i18n infrastructure.
- Depends on analyzer conventions such as `maybe_special_function_p` and stateful diagnostic formatting.
- JSON generation uses GCC JSON wrapper types.

## Integration Points
- `checker-event.cc` uses `fixup_tree_for_diagnostic` and `get_user_facing_name` to improve path messages.
- Bounds, overlap, and SARIF-emitting diagnostics reuse the JSON helpers.
- Summary replay and other analyzer subsystems use `get_ssa_default_def` as a const-correctness workaround.
- Checkers use the call-classification helpers to recognize builtins, analyzer intrinsics, and exception-runtime functions.

## Risks
- Expression reconstruction is heuristic and intentionally incomplete for PHIs, ASM, and other difficult def-sites.
- Location workarounds encode frontend deficiencies; behavior could drift if frontend location semantics change.
- Name-based call matching is pragmatic but weaker than semantic modeling for indirect calls or inline namespace cases.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Diagnostic-path quality, SARIF properties, and readable warning messages are the main runtime signals for these helpers.
- The comments explicitly note TODOs and known frontend-location limitations, which are useful review signals.
