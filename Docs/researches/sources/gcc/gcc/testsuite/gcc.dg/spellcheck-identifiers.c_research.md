# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-identifiers.c

## Purpose
Ensure we don't try to suggest "gtk_widget_showall" for subsequent corrections. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Defined functions: test_1, test_2, test_3, test_4, test_5, test_6. Named aggregates struct GtkWidget, enum foo; typedefs dummy. Relevant file-scope state includes typedef struct GtkWidget { int dummy; } GtkWidget; int array[MAX_ITEM].

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `compile`. Key options: `-fpermissive -fdiagnostics-show-caret`. Observed test signals include `dg-error`, `dg-warning`.
