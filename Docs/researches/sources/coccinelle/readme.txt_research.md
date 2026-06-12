# Research: sources/coccinelle/readme.txt

## Purpose
Provides user-facing documentation for installing, running, testing, and contributing to Coccinelle.

## Important APIs/Data Structures
There are no code APIs. Important content includes installation guidance, environment setup via `env.sh`/`env.csh`, sample `spatch` invocations, documentation hints, runtime dependency notes for OCaml and Python scripting, and contribution sign-off expectations.

## Control Flow
The document flows from overview, installation/run instructions, test invocation examples, runtime dependency notes, and finally contribution policy.

## Dependencies
Mentions runtime dependencies such as `ocamlrun`, `python3-dev`, and TeX-related packages for docs, but does not import or execute anything itself.

## Integration Points
Serves as the onboarding and operational document for users building or running the `sources/coccinelle` subtree.

## Risks
As a plain text document, it can drift from actual build and runtime behavior if not maintained alongside the codebase.

## Test/Build Signals
The signals are external: whether the documented install/test commands still work and whether listed runtime dependencies remain accurate.
