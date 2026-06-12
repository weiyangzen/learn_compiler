# Research: sources/automake/lib/ylwrap

## Purpose
`ylwrap` wraps `lex`, `flex`, `yacc`, or `bison` invocations so their generated output files can be renamed to the filenames Automake wants, while also rewriting embedded `#line` references and header guards.

## Important APIs/Data Structures
- Shell functions `get_dirname`, `guard`, and `quote_for_sed` support path extraction, header-guard normalization, and safe sed-expression construction.
- The command-line interface is structured as `INPUT [OUTPUT DESIRED]... -- PROGRAM [ARGS]...`.
- Internal rewrite programs are accumulated in `sed_fix_filenames` and `sed_fix_header_guards`.
- State variables `input`, `parser`, `prog`, `dirname`, `input_rx`, and `input_sub_rx` control path rewriting and temporary workspace behavior.

## Control Flow
- The script handles help/version, normalizes the input path, and detects DOS-style `y_tab.*` naming.
- It parses output-to-desired-file mappings until `--`, then resolves the generator program path.
- Generation runs inside a temporary directory, isolating raw tool outputs from the source tree.
- On success it rewrites `#line` directives and include/header-guard references, compares non-parser outputs against existing targets to avoid unnecessary rebuilds, updates changed files, and cleans up the temp directory.

## Dependencies
- External tools include `sed`, `mkdir`, `mv`, `rm`, `cmp`, and the actual lexer/parser generator such as `lex`, `flex`, `yacc`, or `bison`.
- Distributed through `lib/local.mk` as an executable helper.
- Tied conceptually to Automake's `lex`/`yacc` language support and configure-time macros such as `m4/lex.m4`.

## Integration Points
- Generated Makefile rules for lexer/parser sources use this helper to bridge generator-default names like `y.tab.c` into project-specific names.
- It preserves incremental-build efficiency by only replacing unchanged secondary outputs when content differs.
- Its header-guard rewrite behavior is specifically important for newer generator outputs that embed guard macros in implementation files.

## Risks
- Filename and `#line` rewriting is regex-driven, so odd generator output can escape the intended substitutions.
- Temporary-directory and compare/update logic is critical for incremental builds; regressions can cause needless recompiles or stale headers.
- Cross-platform path handling is more complex than average because the script explicitly supports DOS-style filenames and Windows drive-path syntax.

## Test/Build Signals
- Successful runs create the desired parser/lexer outputs with rewritten includes and stable timestamps for unchanged secondary outputs.
- A missing parser output is treated as an error, while missing optional headers are tolerated for workflows like `yacc` without `-d`.
- Distribution and executable-bit verification flow through `lib/local.mk`.
