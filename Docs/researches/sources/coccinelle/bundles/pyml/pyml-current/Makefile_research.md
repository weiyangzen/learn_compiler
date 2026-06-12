# Research: sources/coccinelle/bundles/pyml/pyml-current/Makefile

## Purpose
Upstream build system for PyML and its NumPy bridge, handling tool detection, bytecode/native library builds, tests, docs, installation, toplevel executables, and generated wrapper sources.

## Important APIs/Data Structures
- Discovers `ocamlfind`, `ocamlopt`, `utop`, `stdcompat`, and compiler/linker flags.
- Defines library sets for core PyML and NumPy (`LIBRARIES`, `LIBRARIES_NUMPY`).
- Builds `pyml.cma/cmxa/cmxs`, `numpy.cma/cmxa/cmxs`, test executables, docs, `pymltop`, and `pymlutop`.
- Generated-source pipeline: `generate -> pywrappers.ml/pyml_wrappers.inc -> pywrappers.mli`.

## Control Flow
The Makefile first configures the toolchain and version-specific flags, then exposes targets for all major workflows. Generated wrappers are built before the libraries, tests compile against the generated and linked artifacts, and installation publishes both OCaml packages and optional helper executables.

## Dependencies
Depends on OCaml tools, `stdcompat`, Unix libraries, optional `bigarray`, Python development artifacts via the C stubs, and optionally `ocamlfind`/`utop`.

## Integration Points
This file is the operational center of the PyML snapshot. It coordinates wrapper generation from `generate.ml`, builds the core Python binding and the NumPy bridge, and defines the official test/doc/install routines.

## Risks
There are many environment-sensitive branches: OCaml version, `ocamlfind` availability, native compiler availability, and install prefix handling. Generated files and C stub linkage make incremental builds fragile if prerequisites drift.

## Test/Build Signals
Strong signals are `make test`, `make doc`, and successful builds of both `pyml` and `numpy` libraries. The Makefile explicitly provides bytecode/native test targets and helper toplevel executables as further validation.
