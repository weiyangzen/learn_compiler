# Research: sources/bison/src/system.h

Purpose
- Centralizes portability glue, small utility macros, assertion policy, obstack helpers, quoting/escaping helpers, file-extension defaults, and minor compatibility shims for the Bison codebase.

Important APIs/Data Structures
- Defines common macros such as `ARRAY_CARDINALITY`, `STREQ`, `STRPREFIX_LIT`, `PACIFY_CC`, `_`, `N_`, `aver`, `LIST_FREE`, and `deconst`.
- Provides `min_int` and `max_int`.
- Defines obstack helpers `obstack_sgrow`, `obstack_backslash`, `obstack_escape`, `obstack_quote`, and `obstack_finish0`.
- Sets defaults for `OUTPUT_EXT` and `TAB_EXT` and provides the `EX_MISMATCH` exit code.

Control Flow
- Most functionality is macro or inline-helper based rather than runtime stateful logic.
- `obstack_escape` and `obstack_quote` encode Bison-specific M4 escaping rules that many generators depend on.

Dependencies
- Pulls in a wide set of standard and gnulib headers, including `xalloc`, `verify`, `gettext`, `attribute`, and `obstack`.
- Contains compiler-compatibility conditionals for GCC-like toolchains and pre-C99 environments.

Integration Points
- Nearly every C source in this subset includes `system.h`, making it the shared portability baseline.
- The obstack escaping helpers are especially important to the grammar/code scanners and skeleton emitter because they define how user text is made safe for M4 postprocessing.

Risks
- Small changes here have repo-wide blast radius because the header is ubiquitous.
- Macro-heavy APIs can hide side effects or type assumptions, especially around string escaping and list freeing.
- The Bison-specific escaping rules must stay in sync with other output paths, as the comment notes for `output_escaped`.

Test/Build Signals
- Build portability issues often surface here first, especially compiler-warning suppression and missing standard feature definitions.
- Regression tests around generated output should catch escape/quoting regressions even though the helpers themselves are small.
