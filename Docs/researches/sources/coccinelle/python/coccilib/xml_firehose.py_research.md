# Research: sources/coccinelle/python/coccilib/xml_firehose.py

## Purpose
Emits Coccinelle analysis results as Firehose XML, allowing semantic patch findings to be consumed by external static-analysis tooling.

## Important APIs/Data Structures
Defines `import_firehose()` and the `Analysis` class. `Analysis` stores metadata such as SUT identity, generator version, root path, and a `results` list, and exposes `add_result()` and `print_analysis()`.

## Control Flow
`import_firehose()` conditionally imports the Firehose model package into module globals. `Analysis.__init__` gathers metadata from environment variables or constructor arguments. `add_result` appends an issue built through private helpers, which convert Coccinelle locations into Firehose `File`, `Function`, `Range`, and `Location` objects. `print_analysis` builds a Firehose `Analysis`, chooses SUT flavor based on `sut_type`, and writes XML to stdout, optionally suppressing empty output.

## Dependencies
Imports `sys` and dynamically imports `firehose.model`; also relies on environment variables via `os` when configured.

## Integration Points
This module is imported during Python runtime initialization in `yes_pycocci.ml`. Semantic patch scripts can instantiate `Analysis`, feed results, and print Firehose XML as a final report.

## Risks
The Firehose dependency is optional and handled lazily, so misuse without `import_firehose()` yields runtime errors later. The code also writes warnings to stderr for unsupported `sut_type` values and assumes Firehose object APIs remain stable.

## Test/Build Signals
Key signals are successful import when Firehose is installed, correct XML generation for sample locations, and correct suppression behavior when `blank_if_no_results` is set.
