# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/dune-rules.inc
## Purpose
This file is the generated-build routing table for the `stdcompat-current` bundle. It declares a large set of Dune `rule` stanzas that transform `.in` templates into concrete OCaml interfaces, OCaml implementations, test sources, and C stubs through `tools/stdcompatpp.exe`.

## Important APIs/Data Structures
The important structure is the repeated Dune rule tuple: `targets`, `deps`, and `action`. Each rule depends on `tools/stdcompatpp.exe` plus one `.in` template, then streams the template through the generator with `--source-type ocaml` or `--source-type c`. Representative targets in this slice include `stdcompat__hashtbl_ext.mli`, `stdcompat__hashtbl_ext.ml`, `stdcompat__init.mli`, `stdcompat__init.ml`, `stdcompat__root.mli`, `stdcompat__root.ml`, `stdcompat__tools.mli`, `stdcompat__tools.ml`, `stdcompat_tests.ml`, `stdcompat__stubs.c`. The file contains 204 explicit `targets` clauses in total, with 203 OCaml-generation actions and 1 C-generation actions.

## Control Flow
Dune evaluates each stanza independently. For a given target, the action flow is: read template via `with-stdin-from`, open the destination with `with-stdout-to`, then invoke `%{gen}` with the requested source type. The overall control flow is therefore a declarative fan-out from template inputs to generated compatibility modules. The file also generates `stdcompat_tests.ml`, which is the clearest local signal that test code is produced by the same pipeline.

## Dependencies
The file depends directly on Dune rule syntax, the executable `tools/stdcompatpp.exe`, and the presence of matching `.in` templates for every declared target. The generated outputs are typed as OCaml or C solely through the `--source-type` flag, so the generator executable is the real semantic dependency.

## Integration Points
This rule set is the build bridge between versioned interface snapshots and the consumable `stdcompat__*` modules used by the bundle. It integrates test generation (`stdcompat_tests.ml`), low-level runtime glue (`stdcompat__stubs.c`), and many per-module compatibility surfaces such as `stdcompat__arg`, `stdcompat__array`, `stdcompat__format`, and `stdcompat__sys`. Because all outputs are produced through the same generator, any interface drift upstream can propagate broadly through this file.

## Risks
The main risk is scale: a wrong template dependency, mistyped target, or generator flag can silently skew many produced modules. Since the rule body is highly repetitive, copy/paste mistakes are plausible. Another risk is incomplete synchronization between the available templates and the declared targets; Dune will catch missing files, but semantic mismatches only appear later during compile or test phases.

## Test/Build Signals
This is a build-only file, so the direct signal is structural: every rule names concrete dependencies and outputs, making missing templates or generator failures fail fast at build time. The presence of the generated `stdcompat_tests.ml` target shows that the same generation pipeline feeds verification assets, not only library artifacts. The file is also large and regular, which is a positive maintainability signal when audited mechanically, but a negative signal if changes are made manually without generation support.
