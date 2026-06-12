# Research: sources/coccinelle/parsing_c/test_parsing_c.ml

## Purpose
`test_parsing_c.ml` is the command-line test and diagnostics harness for the C parser stack. It wires parsing, unparsing, CFG generation, type annotation, comment annotation, attribute inspection, CPP expansion, macro extraction, and file comparison into runnable actions.

## Important APIs/data structures
- `get_files`: resolves candidate source files using `find`, honoring C vs C++ mode and header inclusion flags.
- Parsing drivers: `new_test_parse_gen`, `test_parse_gen`, `test_parse_c`, `test_parse_h`, `test_parse_ch`, `test_parse_i`, `test_parse`.
- CFG/debug drivers: `local_test_cfg`, `test_cfg`, `test_cfg_ifdef`.
- Unparse/type/comment drivers: `test_parse_unparse`, `test_type_c`, `test_comment_annotater`.
- Comparison helpers: `test_compare_c`, `test_compare_c_hardcoded`.
- Misc tools: `test_attributes`, `test_cpp`, `extract_macros`.
- `actions ()`: returns `Common.cmdline_actions` used to register CLI flags.

## Control flow
- Most actions follow the same pipeline: resolve files, set parser/debug flags, call `Parse_c.parse_c_and_cpp`, then pass resulting AST/token data to a specialized subsystem.
- Parse test functions collect `Parsing_stat` results, build score/status tables, and print recurring token/problem summaries after batch runs.
- CFG actions optionally split `file:function` selectors, parse the file, convert definitions with `Control_flow_c_build.ast_to_control_flow`, run dead-code/loop annotation passes, and emit `.dot` graphs.
- `test_parse_unparse` reparses a file, pretty-prints it through `Unparse_c.pp_program`, and diffs the result against the original source.
- `test_type_c` parses, invokes `Type_annoter_c.annotate_program`, then unparses with type-info printing enabled.
- `actions` is the integration hub: it binds CLI flags to the corresponding test functions through `Common.mk_action_*`.

## Dependencies
- Core parsing: `Parse_c`, `Flag_parsing_c`, `Parsing_stat`.
- AST/control flow: `Ast_c`, `Control_flow_c_build`, `Control_flow_c`.
- Output/transforms: `Unparse_c`, `Pretty_print_c`, `Comment_annotater_c`, `Type_annoter_c`, `Compare_c`.
- CPP/macro analysis: `Cpp_ast_c`, `Cpp_analysis_c`, `Cpp_token_c`.
- Generic utilities: `Common`, `Common.BasicType`.

## Integration points
- Serves as the local executable entry point for parser-related developer workflows.
- Exercises most neighboring modules in `parsing_c`, so it acts as the nearest integration test surface for tokenization, AST construction, typing, and unparsing.
- Uses mutable global flags extensively, so it configures subsystem behavior rather than invoking purely functional APIs.

## Risks
- Many helpers are designed for manual/debug execution and rely on shell commands (`find`, `cat`, `diff`) and hard-coded temp paths, which reduces portability.
- Behavior depends on global flags and mutable parser caches, so action ordering can affect results.
- The harness mostly prints diagnostics rather than asserting programmatically, so regressions may surface as changed text or exit codes instead of structured failures.
- Some code paths are partially stale or commented out (`parse_and_print_sexp`, hard-coded paths, placeholder `test_xxx`).

## Test/build signals
- This file is itself the strongest local test signal: `actions` exposes `--tokens-c`, `--parse-*`, `--parse-unparse`, `--type-c`, `--compare-c`, `--comment-annotater-c`, `--test-cpp`, and macro extraction commands.
- `test_compare_c` converts `Compare_c` results into Unix exit codes, making it suitable for scripting.
- Successful compilation also proves that all referenced subsystem APIs still match their expected signatures.
