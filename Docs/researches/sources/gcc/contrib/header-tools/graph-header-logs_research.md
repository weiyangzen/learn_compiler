# Research: sources/gcc/contrib/header-tools/graph-header-logs

## Purpose
This script converts failure logs produced by `reduce-headers` into a Graphviz graph that explains which headers appear to depend on which other headers based on build-error evidence.

## Important APIs/data structures
Key structures are `header_roots`, `extra_edges`, and `nodes`. `process_log_file` parses compiler diagnostics and include-stack lines, while `build_dot_file` emits a directed graph. `pretty_name`/`unpretty` normalize filenames into Graphviz-safe node ids.

## Control flow
The script parses options for output name and verbosity, then processes each supplied `.log` file or header name with an implicit `.log`. `process_log_file` collects relevant `note:` and `error:` lines, reconstructs include chains from `In file included from` diagnostics, ignores known noisy headers, and records dependency edges labeled by the number of distinct error messages. `build_dot_file` then adds extra red edges for literal `#include` relationships found in the header files themselves and runs `dot` to render a PNG.

## Dependencies
Depends on `headerutils.find_pound_include`, Graphviz `dot`, and the log format produced by GCC compiler diagnostics and `reduce-headers`.

## Integration points
This is a visualization backend for header-reduction experiments. It helps developers inspect why a header could not be removed and where dependency chains arise.

## Risks
The parser is format-sensitive and tuned to specific GCC diagnostic text. Any compiler wording change can degrade the inferred graph. It also ignores many common headers by policy, which can hide context.

## Test/build signals
Success yields `<output>.dot` and `<output>.png`. Verbose mode prints dependency counts and, at higher verbosity, the triggering diagnostics.
