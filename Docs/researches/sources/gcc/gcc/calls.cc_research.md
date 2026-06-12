# Research: sources/gcc/gcc/calls.cc

## Purpose
`calls.cc` is GCC's main RTL call-expansion implementation. It translates tree-level call expressions into RTL call sequences, decides how arguments and return values are passed, prepares call targets and static chains, and arbitrates between normal calls and sibling or tail calls. It also contains policy helpers for call attributes such as `const`, `pure`, `nothrow`, `returns_twice`, `alloca`, and ABI-sensitive pass-by-reference decisions.

## Important APIs/Data Structures
`struct arg_data` is the central per-argument working record. It tracks the source tree, chosen machine mode, precomputed RTL value, register destinations, stack locations, padding and alignment metadata, and special handling for partial register passing or unaligned copies.

Global temporary state includes `stack_usage_map`, `highest_outgoing_arg_in_use`, `stack_usage_watermark`, `stored_args_map`, `stored_args_watermark`, and `stack_arg_under_construction`. These structures let call expansion reason about overlap hazards in outgoing argument areas and about sibling-call safety when reusing incoming argument slots.

Exported entry points in this file include `prepare_call_address`, `expand_call`, `fixup_tail_calls`, `flags_from_decl_or_type`, `call_expr_flags`, `setjmp_call_p`, `gimple_maybe_alloca_call_p`, `gimple_alloca_call_p`, `alloca_call_p`, `pass_by_reference`, `pass_va_arg_by_reference`, `apply_pass_by_reference_rules`, `reference_callee_copied`, `maybe_complain_about_tail_call`, `rtx_for_static_chain`, `must_pass_in_stack_var_size`, `must_pass_in_stack_var_size_or_pad`, `must_pass_va_arg_in_stack`, and `cxx17_empty_base_field_p`.

Target hooks are a major part of the effective API surface. The file relies on `targetm.calls.*` hooks for static chains, argument placement, argument naming rules, split-complex decisions, callee-copy rules, register stack space, and sibling-call feasibility.

## Control Flow
`prepare_call_address` canonicalizes the callee address before emission. It handles indirect descriptor calls, loads or clobbers static-chain state when needed, forces address materialization into registers when calling conventions require it, and preserves `CALL_INSN_FUNCTION_USAGE` with `use_reg`.

`flags_from_decl_or_type` and `call_expr_flags` are the attribute-decoding front door. They merge declaration flags, type attributes, transaction-memory attributes, and special builtin knowledge into the `ECF_*` flag set used throughout expansion.

`expand_call` is the dominant control-flow path. Its high-level sequence is:

1. Determine callee declaration or type, derive call and return flags, and identify special cases such as aggregate return, `alloca`, and descriptor-based calls.
2. Count and classify actual arguments, including ABI-driven complex splitting and hidden structure-return arguments.
3. Initialize cumulative argument state and populate an `arg_data` array through helper routines that choose stack vs register passing, apply by-reference rules, and compute stack layout.
4. Decide whether stack space must be preallocated and whether sibling-call optimization remains legal.
5. Attempt call expansion in one or two passes: first a sibling-call sequence if allowed, then a normal call sequence. Each pass starts a fresh RTL sequence, materializes arguments, computes the argument block, and emits either the candidate sibcall or the normal call.
6. Select the valid sequence, emit it, restore or release temporary state, and return the chosen target RTL.

Tail-call handling is intentionally defensive. `expand_call` disables sibling calls for nested call expansion, variable-size arguments, profile-gated cases, hidden Fortran string-length ABI hazards, return-promotion mismatches, and other ABI or EH constraints. `maybe_complain_about_tail_call` reports failed required-tail-call cases to dumps and diagnostics.

`fixup_tail_calls` performs a cleanup pass after sibling-call generation by removing early `REG_EQUIV` notes for incoming arguments, because those notes become invalid once the incoming argument area may be clobbered by the sibling call sequence.

## Dependencies
This file depends on broad GCC middle-end and back-end infrastructure: trees, gimple, RTL, target hooks, optabs, call graph state, exception and EH utilities, diagnostics, builtins, alias and attribute metadata, and stack or temporary-slot helpers. Its include list shows it sits at a convergence point between tree lowering and target-specific RTL emission.

The implementation is also coupled to ABI globals and macros such as `PREFERRED_STACK_BOUNDARY`, `REG_PARM_STACK_SPACE`, `ACCUMULATE_OUTGOING_ARGS`, `STACK_GROWS_DOWNWARD`, and `PCC_STATIC_STRUCT_RETURN`, which means behavior varies materially by target configuration.

## Integration Points
This file integrates tree call nodes with the target ABI layer. Front-end and gimple code feed it `CALL_EXPR` and `gimple` metadata; the target back end supplies hooks that decide exact register, stack, and static-chain conventions; later RTL passes consume the emitted insns.

It also integrates with diagnostics and optimization control. Call flags influence dead-call elimination of ignored pure or const calls, stack-allocation tracking sets `cfun->calls_alloca`, callgraph reporting records final calls, and tail-call failure reasons are surfaced both to dump files and hard diagnostics for `musttail`-style cases.

## Risks
The file manages substantial mutable global and per-function state while recursively expanding arguments and nested calls. The overlap-tracking maps and stack-save bookkeeping are easy places for latent ABI bugs, especially on targets with preallocated outgoing argument areas or descriptor-based indirect calls.

Sibling-call generation is risk-heavy because it reuses caller-owned storage and depends on strict agreement between caller and callee ABI details, including promoted return modes. A missed constraint here can silently corrupt stack or incoming-argument state.

Attribute-derived fast paths can also be fragile. The optimization that skips expansion of ignored `const` or `pure` calls is only valid when volatility and looping behavior are classified correctly.

## Test/Build Signals
The file contains many `gcc_assert` checks around impossible ABI states, note cleanup, and descriptor/static-chain assumptions. It emits targeted dump messages for tail-call failures and profile-related decisions, which suggests GCC dump files are the intended validation path when debugging this area.

Build-time signals are mainly target breakage: missing or inconsistent `targetm.calls` hook behavior, unsupported calling-convention combinations, or invalid optab/pattern availability would surface during compilation or target bootstrap rather than through isolated unit tests. This file is best validated through ABI-sensitive code-generation tests, sibling-call tests, aggregate-return cases, and target-specific torture coverage.
