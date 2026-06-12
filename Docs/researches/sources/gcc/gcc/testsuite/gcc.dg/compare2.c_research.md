# Research: sources/gcc/gcc/testsuite/gcc.dg/compare2.c

## Purpose
Regression for signedness and range diagnostics, ensuring GCC warns only when mixed signed/unsigned semantics are genuinely problematic and suppresses false positives after folding.

## Important APIs/Data Structures
Defined functions: `f`. The important data model is the promoted type of each operand after folding, especially enums, ternaries, statement expressions, ABS/MOD/DIV results, and small unsigned arithmetic.

## Control Flow
The functions evaluate a set of comparisons or conditionals whose operand types are intentionally close to warning thresholds. There is no runtime oracle; the front end and folder must classify each expression correctly during warning emission.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-Wsign-compare", dg-bogus "changes signedness" "case 1", dg-bogus "changes signedness" "case 2", dg-bogus "changes signedness" "case 3", dg-bogus "changes signedness" "case 4", dg-bogus "changes signedness" "case 5", dg-warning "different signedness" "case 6"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
Warning-quality regressions are the central risk. The folder must reason about sign, range, and truth-value results after simplification without inventing spurious signedness diagnostics.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-Wsign-compare"`.
