# Research: sources/coccinelle/tools/spgen/examples/context.c

## Purpose
Minimal arithmetic example for demonstrating context-rule generation or matching over assignments and function calls.

## Important APIs/Data Structures
- Function `g(int u, int v)` computes a quotient.
- Function `f(int xx, int yy)` computes a product and augments it with `g(...)`.

## Control Flow
`f` multiplies its arguments, then rewrites `i` using a nested call to `g`, creating a simple control-free data-flow example.

## Dependencies
Pure C snippet with no includes.

## Integration Points
Useful as a fixture for `spgen` rules that need positions on expressions, assignments, or nested call structures.

## Risks
The example is tiny and intentionally narrow, so any conclusions from it about real-world matching behavior are limited.

## Test/Build Signals
No explicit tests. It serves as an example/fixture input.
