# Research: sources/distcc/src/arg.c

## Purpose
`arg.c` is distcc's command-line normalization and eligibility scanner for compiler invocations. It decides whether a command can be distributed, identifies input and output files, rewrites action or file arguments when needed, and expands `-Wp,` preprocessor options into a simpler internal form.

## Important APIs/Data Structures
- `dcc_scan_args(...)`: the core parser; it copies `argv`, identifies source/output files, rejects known local-only cases, and appends an implied `-o` when needed.
- `dcc_set_action_opt(...)`: rewrites `-c` or `-S` to another action such as `-E`.
- `dcc_set_output(...)` and `dcc_set_input(...)`: rewrite the discovered output or input operands in-place on a malloc-owned argument vector.
- `dcc_expand_preprocessor_options(...)`: expands `-Wp,...` bundles into ordinary arguments, using internal helpers `count_extra_args()` and `copy_extra_args()`.
- `dcc_argv_append(...)`: simple append helper used by several normalization paths.

## Control Flow
`dcc_scan_args()` first duplicates the argument vector with spare capacity, then performs a linear scan over options and positional arguments. It short-circuits on known local-only patterns such as `-E`, dependency-only `-M*` modes, `-march=native`, coverage/profile outputs, unsupported `-x` languages, and some assembler-output flags. If it reaches the end with a valid compile or assemble action and one visible source, it computes or inserts an output path and returns success.

## Dependencies
The file depends on filename and language helpers from `distcc.h`/`util.h`, exit codes, tracing, and the malloc-owned argument-vector conventions provided by `argutil.c`.

## Integration Points
`compile.c` uses `dcc_scan_args()` before deciding whether to distribute work. `cpp.c` and remote-compile preparation use the rewrite helpers to build preprocessor or server-side command lines. `dotd.c` also reuses the scan logic to infer where dependency output should go.

## Risks
The parser is intentionally heuristic and only covers a subset of compiler option behavior. Comments already call out missing support for some `-x` and `-Wp` semantics. There are also ownership quirks: the file duplicates and rewrites `argv`, and comments note leak-prone paths. Any mismatch between `dcc_scan_args()`'s detection rules and `dcc_set_output()`/`dcc_set_input()` can break rewritten command lines.

## Test/Build Signals
The strongest signals are behavioral tests across GCC/Clang command-line variants: explicit and implicit compilers, missing `-o`, `-Wp,-MD,...`, coverage flags, assembler cases, and output-to-stdout rejection. Build-time signals are clean compilation and the absence of warnings around argument rewriting and string allocation.
