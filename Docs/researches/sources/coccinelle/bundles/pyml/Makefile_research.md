# Research: sources/coccinelle/bundles/pyml/Makefile

## Purpose
Bundle wrapper for the vendored PyML library, adapting its upstream build products and generated sources to the Coccinelle bundle framework.

## Important APIs/Data Structures
- Declares bundled modules, interfaces, C objects, and generated side products.
- Chooses `PYML_VERSION=current` and maps to `pyml-current`.
- Contains rules to build and run `generate`, create `pywrappers.mli`, preprocess `pyml_arch.ml`, and link helper binaries.

## Control Flow
The wrapper delegates common work to `../Makefile.bundles` and `../../Makefile.package`, but adds substantial rules for generated wrapper sources and architecture-specific preprocessing before normal compilation proceeds.

## Dependencies
Depends on the bundle build framework, `stdcompat`, OCaml toolchain variables, upstream PyML sources, and the generated `generate` executable.

## Integration Points
This file is what makes the upstream PyML source snapshot consumable inside the larger repository while preserving its generated-wrapper workflow.

## Risks
The wrapper is sensitive to OCaml native/bytecode mode, compiler discovery, generated-source freshness, and library path setup for running `generate`. Any mismatch in generated outputs can cascade into many build failures.

## Test/Build Signals
Successful production of generated wrapper files, `pyml` libraries, and any optional native/shared artifacts is the main signal. `distclean` removing `.prepare` also reflects generated-state sensitivity.
