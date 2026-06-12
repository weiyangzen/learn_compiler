# Research: sources/coccinelle/bundles/pyml/pyml-current/pyutop.ml

## Purpose
`pyutop.ml` is a tiny entry point that launches the UTop-based interactive environment for the bundled PyML setup.

## Important APIs/Data Structures
- Sole top-level expression: `UTop_main.main ()`.

## Control Flow
- Module initialization immediately transfers control to `UTop_main.main`.
- There is no local branching, setup logic, or error handling in this file.

## Dependencies
- `UTop_main` from the UTop ecosystem.

## Integration Points
- Serves as the UTop counterpart to `pytop.ml`.
- Packaging or build rules can point a dedicated executable at this module to provide an interactive shell.

## Risks
- All behavior depends on external UTop configuration; this file provides no guardrails.
- If linked into a non-UTop-capable environment, startup will fail elsewhere with little local context.

## Test/Build Signals
- The file has no self-tests.
- Successful linking and startup of the associated executable are the main signals that it is wired correctly.
