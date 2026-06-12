# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/back.ml

## Purpose
This module is the backend driver. It sequences command-line-driven side effects such as interpretation, error listing, `.cmly` emission, parser code generation, printing, interface writing, and final timing.

## Important APIs/Data Structures
- `write program` prints an IL program to `Settings.base ^ ".ml"` via `Printer.Make`.
- The rest of the module is top-level initialization with no reusable API.
- It conditionally invokes `Interpret.run`, `LRijkstra.Run`, `Cmly_write.write`, `CoqBackend.Run`, `TableBackend.Run`, `CodeBackend.Run`, `Inliner.inline`, and `Interface.write`.

## Control Flow
Evaluation order matters. The module first lets interpretation-oriented flags short-circuit execution. If `--list-errors` is set, it runs `LRijkstra` and exits. It may emit a `.cmly` file, then chooses among Coq, table, or code backends. The code backend path additionally runs the inliner before printing the generated `.ml` file. Finally it writes the interface and records a timing tick.

## Dependencies
It depends on `Settings`, `Interpret`, `LRijkstra`, `Printer`, `Cmly_write`, `Cmly_read` (dead typecheck hook), `CoqBackend`, `TableBackend`, `CodeBackend`, `Inliner`, `Interface`, `Front`, and `Time`.

## Integration Points
This is the glue between front-end analyses and every backend artifact produced by Menhir. The dead `Cmly_read` reference ensures the reader stays typechecked against the writer/format.

## Risks
The script-like top-level structure means side effects happen at module initialization time. Flag combinations must remain coherent; otherwise control can exit early or emit inconsistent artifacts.

## Test/Build Signals
Integration tests should exercise the major flag branches: interpret-only, list-errors, cmly emission, Coq backend, table backend, and default code backend with inlining. The printed `.ml` file should include location directives as documented.
