# Research: sources/coccinelle/ctl/test_ctl.ml

## Purpose
Acts as executable documentation and regression coverage for the CTL subsystem by instantiating the wrapper engine with a simple string environment and synthetic graphs.

## Important APIs/Data Structures
Defines `SIMPLE_ENV`, `WRAPPER_PRED`, `EXAMPLE_ENGINE`, graph builder `mkgraph`, substitution helpers `(-->)` and `(-/->)`, formula builder `mkanno`, and example runners such as `ex1`, `ex1nc`, and `ex2`.

## Control Flow
The file constructs graphs and label functions, builds CTL formulas, and feeds them through `satbis` or `satbis_noclean` to observe match and witness behavior. Most of the file is declarative setup for these calls.

## Dependencies
Depends on `Wrapper_ctl`, `Ctl_engine`, `Ast_ctl`, and the graph infrastructure in `Ograph_extended`.

## Integration Points
Provides a direct verification surface for the CTL engine and wrapper layers and doubles as a usage example for future maintainers.

## Risks
Example code can go stale as interfaces evolve, so it may stop representing real usage patterns unless maintained alongside the core modules.

## Test/Build Signals
Successful compilation and execution of these examples is a strong signal that the CTL AST, engine, and wrapper contracts still align.
