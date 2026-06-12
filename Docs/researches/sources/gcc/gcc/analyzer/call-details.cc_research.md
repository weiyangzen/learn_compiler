# Research: sources/gcc/gcc/analyzer/call-details.cc

## Purpose
This file implements a callsite helper object that packages the GIMPLE call statement, region-model state, argument accessors, default result modeling, and overlap diagnostics for modeled functions.

## Important APIs/Data Structures
- `call_details` implementation for:
  - call/LHS capture
  - argument access (`get_arg_tree`, `get_arg_svalue`, `deref_ptr_arg`, `get_arg_string_literal`)
  - result assignment (`maybe_set_lhs`, `set_any_lhs_with_defaults`)
  - attribute queries (`lookup_function_attribute`)
  - dump support and text-art widgets
  - string validation and overlap warnings
- Internal helpers:
  - `const_fn_p`
  - `maybe_get_const_fn_result`
  - `get_result_size_in_bytes`
- Diagnostic subclass `overlapping_buffers`.

## Control Flow
- The constructor records the call, model, context, and any LHS region/type derived from `gimple_call_lhs`.
- `set_any_lhs_with_defaults` selects default result semantics in priority order:
  - const-function summary value for `__attribute__((const))`
  - heap allocation plus unknown contents for `malloc`
  - conjured value otherwise
- If `alloc_size` is present, it computes a symbolic result size from one or two call arguments and sets dynamic extents on the returned region.
- `complain_about_overlap` dereferences two pointer arguments, checks base-region identity, forms symbolic byte ranges, and emits a pending diagnostic if the ranges intersect.

## Dependencies
- `region_model`, `region_model_context`, `region_model_manager`, and many `svalue`/`region` subclasses.
- GCC attribute lookup and GIMPLE pretty-printing.
- SARIF emission for overlap diagnostics.
- Text-art dump widgets for developer debugging.

## Integration Points
- Modeled builtins and known functions use `call_details` as their main callsite interface.
- `call-info` reconstructs `call_details` from saved edge metadata.
- Overlap warnings flow into the analyzer diagnostic pipeline through `pending_diagnostic`.

## Risks
- Default result modeling is intentionally approximate; incorrect attribute metadata can mis-model allocation or purity behavior.
- Overlap detection bails out for unknown pointer values, so imprecision suppresses warnings.
- The file mixes user-facing diagnostics with low-level modeling helpers, so behavior changes can have broad ripple effects.

## Test/Build Signals
- Analyzer-only compilation via `ENABLE_ANALYZER`.
- Dump helpers and SARIF properties provide strong debugging signals when validating model behavior.
- Warning option `OPT_Wanalyzer_overlapping_buffers` is the controlling diagnostic switch for the overlap path.
