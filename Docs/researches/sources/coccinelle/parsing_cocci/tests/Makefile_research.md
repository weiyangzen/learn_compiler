# Research: sources/coccinelle/parsing_cocci/tests/Makefile

## Purpose
This `Makefile` is a simple parser-regression driver for numbered `.cocci` test cases under `sources/coccinelle/parsing_cocci/tests/`. It turns each input into a corresponding `.output` file by invoking `../cocci_parser`.

## Important APIs/data structures
- `all` enumerates `1.output` through `30.output`.
- Each target follows the same rule shape: `<n>.output: <n>.cocci ../cocci_parser` then runs `../cocci_parser <n>.cocci > <n>.output`.
- `clean` removes one- and two-digit `.output` files with `/bin/rm ?.output ??.output`.

## Control flow
- Running `make` builds every numbered output serially according to make's dependency graph.
- Each output depends on both the input `.cocci` file and the parser executable, so parser rebuilds retrigger output generation.
- `clean` is destructive but scoped to generated output names in this directory.

## Dependencies
- Hard dependency on a sibling executable `../cocci_parser`.
- Implicit dependency on GNU make or a compatible `make` implementation and the numbered `.cocci` fixtures.

## Integration points
- Serves as the closest explicit test signal for the parsing pipeline studied in these modules.
- Useful for validating changes in modules that affect parsing, AST normalization, annotation, or unparsing if `cocci_parser` runs those stages.

## Risks
- The file is repetitive and manually enumerated; adding or renumbering tests requires touching multiple lines.
- Outputs are generated but not compared against golden files inside this `Makefile`, so regressions require manual diffing or an external harness.
- `clean` assumes only one- or two-digit outputs exist.

## Test/build signals
- Strongest direct test/build signal in the listed set: successful `make` proves `../cocci_parser` can parse the 30 numbered samples.
- Failures localize quickly to a specific test case because every output has its own rule.
