# Research: sources/coccinelle/tools/spgen/source/spgen_test.ml

## Purpose
Runs `spgen` regression tests by generating `.actual.cocci` files from fixture pairs and comparing them against `.expected` outputs, then reparsing the results with Coccinelle.

## Important APIs/Data Structures
- Constants `timeout_per_file`, `exp_ext`, `act_ext`, `score_ext`
- `get_diff`
- `compare_one`
- `print_update_regression`
- `regression_test`

## Control Flow
`regression_test` finds all non-empty `.expected` files, runs `compare_one` for each, which invokes `Spgen.run`, reparses the generated output with `Parse_cocci.process`, diffs against expected output, and records results in the project’s score-table format before printing aggregated statistics.

## Dependencies
Uses `Common`, `Spgen`, `Parse_cocci`, `Flag`, and external `diff`.

## Integration Points
Invoked through `main.ml --test` and depends on standardized fixture triplets (`.cocci`, `.config`, `.expected`).

## Risks
The harness assumes a specific fixture naming convention and a working parser environment. It does not isolate global parser flags beyond relying on `spgen.ml` cleanup.

## Test/Build Signals
This file is itself the main build/test signal for `spgen`: passing tests require exact expected output and successful parse validation of the generated file.
