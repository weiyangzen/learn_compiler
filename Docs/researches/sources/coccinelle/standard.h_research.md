# Research: sources/coccinelle/standard.h

## Purpose
- This header is a builtins/macro prelude for the Coccinelle C parser, intended to be passed through the `--macro-file-builtins` path mentioned in the file comment.
- It normalizes problematic system and kernel macros into parser-friendly placeholders so semantic matching can proceed even when the original macro bodies would distort control flow or syntax.

## Important APIs/Data Structures
- Primary API surface is the large macro table, including entries such as `FOO_METH_TEST, __init, __initconst, __page_aligned_data, __page_aligned_bss, __always_unused, __visible, __exit, __user, __iomem, __initdata, __exitdata, __devinit, __devexit, __devinitdata, __cpuinit, __cpuinitdata, __init_or_module`.
- Parser hint tokens include `MACROANNOTATION, MACROSTATEMENT, YACFE_ATTRIBUTE, YACFE_DECLARATOR, YACFE_IDENT_BUILDER, YACFE_ITERATOR, YACFE_STATEMENT, YACFE_STRING`, which act as semantic markers rather than real runtime definitions.
- Comments document categories such as attributes, strings, declarations, and statement-like macros, which effectively partition the data model used by the parser.

## Control Flow
- There is no runtime control flow; the effective flow is preprocessor substitution from top to bottom as the parser resolves known builtins.
- The comments describe a decision point between expanding a macro accurately versus collapsing it into a safe placeholder when free variables or control-flow side effects would otherwise mislead the engine.

## Dependencies
- Depends on the Coccinelle parser honoring the hint strings and placeholder conventions documented in the comments.
- Its macro vocabulary is shaped by Linux kernel headers plus selected compiler-specific spellings, so it implicitly depends on those external dialects.

## Integration Points
- Integrates directly with parser startup through the `--macro-file-builtins` option called out in the file header comment.
- Feeds both test fixtures and real semantic patch runs by making macro-heavy code parse into a stable internal representation.

## Risks
- Any placeholder macro is an approximation; if a real macro carries essential side effects or binding structure, over-simplification can hide bugs or create false positives.
- The table can go stale as kernel and compiler attributes evolve, leaving unrecognized spellings that degrade parse coverage.

## Test/Build Signals
- Contains 277 `#define` entries, which is a strong signal that the file is configuration data for parsing rather than a normal header.
- The introductory comments explicitly mention parser builtins, macro extraction, and test-oriented hints, tying the file to parser regression behavior.
