# Research: sources/gcc/gcc/cobol/genmath.cc

## Purpose
`genmath.cc` implements COBOL arithmetic lowering. It translates ADD, SUBTRACT, MULTIPLY, DIVIDE, generic binary operators, and related exception clauses into either optimized direct GENERIC integer operations or calls into libgcobol runtime arithmetic helpers. It also owns the setup and dispatch logic for arithmetic error labels and compute-error status propagation.

## Important APIs/Data Structures
- Public setup helpers `set_up_on_exception_label` and `set_up_compute_error_label` allocate and initialize per-label arithmetic bookkeeping.
- Internal orchestration centers on `arithmetic_operation`, which packages operand/result `cbl_refer_t` arrays, rounded-mode metadata, flags such as `ON_SIZE_ERROR` and `REMAINDER_PRESENT`, and invokes named runtime helpers through `gg_call`.
- Error-path support is split between `set_up_arithmetic_error_handler` and `arithmetic_error_handler`, which create label structures and emit generated branches based on the compute-error word.
- Fast-path predicates and helpers include `is_somebody_float`, `all_results_integer`, `all_refers_integer`, `largest_binary_term`, and the specialized `fast_add`, `fast_subtract`, `fast_multiply`, and `fast_divide`.
- Public parser entry points implemented here include the overloaded `parser_add`, `parser_subtract`, `parser_multiply`, `parser_divide`, and `parser_op`.
- The code manipulates `cbl_num_result_t`, `cbl_refer_t`, `cbl_field_t`, and `cbl_label_t`, along with GCC `tree` nodes created by `gengen`.

## Control Flow
Each public arithmetic entry point follows the same broad pattern. It traces/parses diagnostics, checks whether a fast integer-only lowering is legal, and if so emits direct GENERIC loads/stores and arithmetic. If that is not possible, it initializes or selects a compute-error storage location, determines whether any operands/results are floating-point, selects a format-specific runtime helper sequence, and then emits optional ON SIZE ERROR / NOT ON SIZE ERROR branches.

`arithmetic_operation` is the hub of the slow path. It normalizes result descriptors, creates temporary remainder storage when division needs delayed movement, builds referlet arrays, calls the runtime helper by name, invokes `__gg__process_compute_error` when the compute-error word becomes nonzero, and finally moves any deferred remainder into the user target. The surrounding statement generators then call `arithmetic_error_handler` to thread control into label-owned goto pairs.

The fast paths bypass runtime helpers only for narrowly defined integer layouts. They inspect field categories and capacities, compute a suitable intermediate type, load raw binary values, and write results directly through typed pointers into backing storage. This split makes control flow dependent on both COBOL arithmetic format and data representation.

## Dependencies
- Depends directly on GCC `tree` APIs via `gengen.h` helpers such as `gg_assign`, `gg_define_variable`, `gg_call`, `gg_get_address_of`, `gg_indirect`, and `IF`/`ELSE`/`ENDIF`.
- Pulls in COBOL semantic and utility headers including `symbols.h`, `structs.h`, `inspect.h`, `show_parse.h`, and `genapi.h`.
- Integrates with libgcobol runtime arithmetic helpers named `__gg__add_*`, `__gg__subtract*`, `__gg__multiply*`, `__gg__divide*`, `__gg__pow`, and `__gg__process_compute_error`.
- Uses shared global nodes and exception globals such as `integer_zero_node`, `var_decl_default_compute_error`, and `var_decl_exception_code` defined elsewhere.

## Integration Points
- This file is the arithmetic implementation behind the declarations in `genapi.h`.
- It relies on field-access helpers like `get_binary_value`, `get_binary_value_tree`, `refer_offset`, `member`, `parser_move`, and `build_array_of_referlets`, making it a midpoint between semantic field descriptions and raw GENERIC emission.
- Labels prepared here are consumed by broader statement-lowering logic when ON SIZE ERROR blocks and declarative exception handling are built.
- `parser_op` provides an integration bridge for generic expression compilation by mapping operator characters to the statement-oriented arithmetic APIs.

## Risks
- Fast-path eligibility is intentionally narrow and encoded with many field-category assumptions. A new numeric representation or a subtle attribute change can silently force slow-path behavior or, worse, make a fast-path incorrect.
- The code mixes runtime-helper sequencing with direct memory writes. Bugs in remainder handling, operand ordering, or rounded-mode packing would be difficult to diagnose because the behavior depends on format-specific branches.
- Error semantics are subtle: ON SIZE ERROR suppresses normal exception propagation by clearing the global exception code, while still preserving compute-error status. That coupling makes exception regressions plausible.
- Several paths use raw arrays, counts, and optional pointer arguments. Division formats and the reversed operand conventions in parts of the API are especially easy to misuse.
- There is at least one suspicious maintenance hazard in the divide slow path where a format-1 division phase uses the multiply phase-1 runtime helper name, which may be correct by convention but deserves scrutiny during review.

## Test/Build Signals
- The file is rich in debug and observability hooks: `Analyze()`, `SHOW_PARSE`, `TRACE1`, `gcc_assert`, `assert`, and `abort()` on impossible states.
- Runtime-helper naming is effectively part of the ABI; successful linking and arithmetic correctness both depend on those symbols existing with matching semantics.
- Tests should cover integer fast paths versus float/runtime paths, `GIVING` versus non-`GIVING`, corresponding arithmetic, division with remainder, explicit compute-error labels, and ON/NOT ON SIZE ERROR control flow.
- Because behavior depends on exact field kinds and capacities, regression coverage should include binary numeric fields, floats, indexes/pointers accepted as integer-like terms, and cases that intentionally fall back to runtime arithmetic.
