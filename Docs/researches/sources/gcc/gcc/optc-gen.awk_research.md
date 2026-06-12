# Research: sources/gcc/gcc/optc-gen.awk

## Purpose
`optc-gen.awk` generates the main C source for GCC option metadata and auto-handlers from the option records produced by `opt-gather.awk`. It is the generator that materializes enum tables, `cl_options`, `cl_enums`, global option initializers, and auto-generated option implication handlers.

## Important APIs/data structures
- Input-side helper contracts come from `opt-functions.awk` and `opt-read.awk`, especially arrays like `opts`, `flags`, `help`, `langs`, `enum_names`, and lookups such as `opt_args`, `flag_set_p`, `var_name`, `opt_enum`, and `switch_flags`.
- Generated outputs include `global_options_init`, `global_options`, `global_options_set`, `lang_names`, `cl_enums`, `cl_options`, `common_handle_option_auto`, per-language `*_handle_option_auto`, `cpp_handle_option_auto`, and `cl_vars`.
- Internal AWK state tracks `EnabledBy` and `LangEnabledBy` relationships through `enabledby`, `enables`, and `enablesif`.

## Control flow
- The whole generator runs in `END`, after `opt-read.awk` has populated option records.
- It first merges duplicate option rows, then validates special flags such as `EnabledBy`, `LangEnabledBy`, and `Param`.
- It emits enum descriptors and global-option initializers, constructs the `cl_options` array with alias/negative/back-chain metadata, and finally emits auto-generated runtime handlers for implied options and cpp option syncing.

## Dependencies
- Hard dependency on the data/utility contracts from `opt-functions.awk` and `opt-read.awk`.
- Generated code includes `opts.h`, `intl.h`, `insn-attr-common.h`, optional headers from `header_name`, and any `n_extra_c_includes`.

## Integration points
- The generated `cl_options` and `cl_enums` drive runtime parsing in `sources/gcc/gcc/opts-common.cc`.
- The emitted auto-handlers are invoked by option-processing code to realize `EnabledBy`, `LangEnabledBy`, and `CPP()` semantics.
- Plugin builds use the generated `cl_vars` table when `ENABLE_PLUGIN` is set.

## Risks
- The script enforces many invariants with emitted `#error` lines; malformed option descriptions break the generated C at compile time.
- Back-chain and alias generation are subtle; mistakes here can change option decoding behavior globally.
- Duplicate option rows are intentionally merged, so inconsistent help text or flags can create hard-to-debug generator failures.

## Test/build signals
- Primary build signal is successful generation and compilation of `options.cc`-style output.
- There are no AWK selftests in this file; validation relies on emitted `#error`s plus downstream option-parsing tests and bootstrap coverage.
