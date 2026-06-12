# Research: sources/gcc/gcc/c-family/c-pragma.cc

## Purpose

`c-pragma.cc` is the shared implementation of C-family pragma handling. It registers built-in pragmas with libcpp, parses pragma payloads using front-end tokenization hooks, mutates front-end and target state, maintains several pragma-specific stacks, and provides a registration/dispatch layer for target code and plugins.

## Important APIs and Data Structures

- `align_stack` and `alignment_stack`: stack for `#pragma pack` push/pop state, with `default_alignment` preserving the pre-stack global alignment.
- `pending_weaks`: delayed `#pragma weak` records for declarations not yet seen.
- `pending_redefine_extname` and `pragma_extern_prefix`: deferred renaming state for symbol-name rewriting pragmas.
- `visstack`: visibility push/pop stack keyed by a `kind` discriminator so different visibility mechanisms cannot be mixed accidentally.
- `pragma_diagnostic_data`: parser/result object for `#pragma GCC diagnostic`, including mode, option string, and source locations.
- `opt_stack` and `options_stack`: snapshot stack for `#pragma GCC push_options` / `pop_options`, preserving both binary option nodes and the original pragma string lists.
- `registered_pragmas` containing `pragma_data` and `internal_pragma_handler`: dynamic registry for plugin or target-added pragmas, including optional early handlers and optional extra data.
- Core registration and dispatch APIs: `c_register_pragma*`, `c_invoke_pragma_handler`, `c_invoke_early_pragma_handler`, and `c_pp_invoke_early_pragma_handler`.

## Control Flow

1. `init_pragma` is the main setup routine. It registers OpenACC/OpenMP deferred pragmas when enabled, built-in GCC/STDC pragmas, target-specific pragmas through `REGISTER_TARGET_PRAGMAS`, and plugin-defined pragmas through `PLUGIN_PRAGMAS`.
2. When libcpp encounters a deferred pragma, it supplies an id that is either one of the built-in enum values or an index into `registered_pragmas`.
3. Handler functions parse pragma tokens through `pragma_lex`, typically validate the syntax, then mutate shared state:
   - `handle_pragma_pack` manipulates `maximum_field_alignment` through `push_alignment` and `pop_alignment`.
   - `handle_pragma_weak` and `maybe_apply_*pragma_weaks` convert pending weak declarations into weak refs or aliases.
   - `handle_pragma_scalar_storage_order` sets `global_sso`, and `maybe_apply_pragma_scalar_storage_order` applies it later to record/union types.
   - `handle_pragma_redefine_extname`, `add_to_renaming_pragma_list`, and `maybe_apply_renaming_pragma` coordinate deferred assembler-name rewriting.
   - `handle_pragma_visibility` and `push_visibility` / `pop_visibility` manage default symbol visibility.
   - `handle_pragma_diagnostic_impl` parses push/pop/ignored/error/warning requests and routes them into the diagnostics subsystem, with separate early and preprocessor modes.
   - `handle_pragma_target`, `handle_pragma_optimize`, `handle_pragma_push_options`, `handle_pragma_pop_options`, and `handle_pragma_reset_options` manipulate target/optimization option nodes and builtin exposure.
   - `handle_pragma_message`, `handle_pragma_float_const_decimal64`, and `handle_pragma_ignore` provide smaller user-facing behaviors.
4. Early-handler dispatch exists because some front ends need pragma effects during lexing before normal pragma processing occurs.

## Dependencies

- Front-end shared state from `c-common.h`, `opts.h`, `diagnostic.h`, `attribs.h`, `varasm.h`, and `stringpool.h`.
- Target and optimization hooks from `target.h`, `tm_p.h`, and target option node builders/restorers.
- Symbol-table integration through `cgraph.h`, `symtab`, `assemble_alias`, and visibility globals.
- Plugin support through `plugin.h` and `invoke_plugin_callbacks`.
- Option suggestion support through `opt-suggestions.h` for typo hints in `#pragma GCC diagnostic`.

## Integration Points

- Front ends call `pragma_lex`, `pragma_lex_discard_to_eol`, and the `maybe_apply_*` hooks at declaration/type construction time to realize deferred pragma effects.
- Libcpp uses the ids registered here to create deferred pragma tokens that both preprocess-only code and normal parsing can understand.
- Target code can extend the pragma surface through `REGISTER_TARGET_PRAGMAS`; plugins can do the same through `PLUGIN_PRAGMAS`.
- Diagnostics, optimization nodes, symbol renaming, visibility defaults, and struct layout behavior all receive pragma-driven mutations from this file.

## Risks

- The file maintains many independent global stacks and pending vectors. Mismatched push/pop behavior or forgotten cleanup can leak state across declarations or files.
- Several pragmas intentionally behave differently in C and C++, and some are ignored or downgraded to warnings in one language. Extending them requires preserving these dialect boundaries.
- Renaming logic must reconcile `#pragma redefine_extname`, `#pragma extern_prefix`, and explicit `asm` names; the code already documents conflict cases where first-writer wins.
- Early-handler and normal-handler execution can diverge if only one path is updated, especially for preprocessor-affecting pragmas like diagnostics and target options.
- Many handlers validate token shapes manually. Grammar drift or front-end tokenization changes can silently break a pragma without compiler crashes.

## Test/Build Signals

- The file contains no local selftests.
- Its main signals are explicit warnings, pedwarns, and errors for malformed or unsupported pragmas, invalid option names, stack underflow, or target restrictions.
- `c_pp_lookup_pragma` and registered ids provide an observable contract for preprocess-only emission in `c-ppoutput.cc`.
- Build behavior is sensitive to flags such as `flag_openmp`, `flag_openacc`, `flag_preprocess_only`, and target support hooks, so coverage needs multi-mode compiler tests rather than unit tests.
