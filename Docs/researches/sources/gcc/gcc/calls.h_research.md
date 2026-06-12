# Research: sources/gcc/gcc/calls.h

## Purpose
`calls.h` declares the public call-expansion interface used by GCC code that needs to inspect call properties or ask the RTL layer to materialize a function call. It also defines `function_arg_info`, the compact descriptor GCC uses to reason about ABI-visible argument properties before and after promotion.

## Important APIs/Data Structures
`class function_arg_info` is the core data structure in this header. It stores:

- `tree type`, when the original gimple-level type is known.
- `machine_mode mode`, which may represent either the source mode or the promoted mode depending on context.
- `named`, which distinguishes named arguments from variadic `...` arguments.
- `pass_by_reference`, which records a later ABI decision to describe a pointer argument instead of the original object.

Its helper methods encode important ABI queries: `aggregate_type_p`, `type_size_in_bytes`, `promoted_size_in_bytes`, `end_marker_p`, and the `end_marker` constructor used when querying target hooks for the sentinel argument position.

The exported function set covers four main themes:

- Call property classification: `flags_from_decl_or_type`, `call_expr_flags`, `setjmp_call_p`, `gimple_maybe_alloca_call_p`, `gimple_alloca_call_p`, `alloca_call_p`.
- Call emission: `prepare_call_address`, `shift_return_value`, `expand_call`, `fixup_tail_calls`.
- ABI decision helpers: `pass_by_reference`, `pass_va_arg_by_reference`, `apply_pass_by_reference_rules`, `reference_callee_copied`, `must_pass_in_stack_var_size`, `must_pass_in_stack_var_size_or_pad`, `must_pass_va_arg_in_stack`.
- ABI-adjacent utility hooks: `maybe_complain_about_tail_call`, `rtx_for_static_chain`, `cxx17_empty_base_field_p`.

## Control Flow
The header itself contains little runtime control flow, but it defines the call-analysis workflow expected by its consumers. A caller typically constructs a `function_arg_info`, optionally transforms it through `apply_pass_by_reference_rules`, uses stack-passing predicates to determine legal placement, and then hands the resulting metadata to target hooks or `expand_call`.

The `end_marker` helper is especially important to control flow around argument scanning. It gives targets a consistent sentinel when asking where the "next argument register" would be after the final real argument.

## Dependencies
`calls.h` depends on GCC tree and RTL types being visible before inclusion. It relies on ABI macros such as `TYPE_MODE`, `AGGREGATE_TYPE_P`, `int_size_in_bytes`, and `GET_MODE_SIZE`, so it is tightly coupled to GCC's middle-end type system and machine-mode abstraction.

The declarations also imply dependency on target-specific calling convention code, since several functions are thin public wrappers around back-end hook decisions.

## Integration Points
This header is the contract between higher-level GCC passes and `calls.cc`. Gimple and tree code use it to classify call side effects or stack-allocation behavior; target-call logic uses it to exchange promoted argument metadata; RTL expansion code uses it to emit actual calls or repair tail-call side effects.

Because `function_arg_info` allows mode-only construction, it also supports libgcc and other helper-call paths where a full tree type is unavailable.

## Risks
The primary risk is semantic ambiguity in `function_arg_info::mode`. The header explicitly allows that field to mean either pre-promotion or post-promotion mode depending on context, so consumers must choose the correct size helper and not mix the two interpretations.

Another risk is incomplete type information. Some APIs allow `type == NULL_TREE`, which is necessary for internal helper calls but means callers cannot assume tree-based properties exist.

## Test/Build Signals
This header provides strong compile-time shape checking because the APIs are explicit and type-rich, but it has little intrinsic runtime validation. The main signals are whether callers use the right constructors and whether target hook interactions compile cleanly.

Effective validation comes from ABI and code-generation tests that exercise by-reference passing, variadic arguments, aggregate arguments, tail-call diagnostics, and stack-vs-register classification paths that begin with `function_arg_info`.
