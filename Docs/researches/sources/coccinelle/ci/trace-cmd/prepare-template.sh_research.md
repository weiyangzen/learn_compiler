# Research: sources/coccinelle/ci/trace-cmd/prepare-template.sh

## Purpose
This provisioning script installs the system and OCaml dependencies required for a trace-cmd-enabled Coccinelle CI runner template. It also builds and installs libtraceevent, libtracefs, and trace-cmd from upstream Git repositories, then initializes an OPAM switch with the OCaml packages needed by the project.

## Important APIs/Data Structures
- Shell options: `set -ex`
- APT setup:
  - writes `/etc/apt/apt.conf.d/90forceyes`
  - runs `apt-get update`
  - installs development packages including `autoconf`, `automake`, `opam`, `python3-dev`, `swig`, `libaudit-dev`, etc.
- Source builds:
  - clones and installs `libtraceevent`
  - clones and installs `libtracefs`
  - clones and installs `trace-cmd` with `PYTHON_VERS=python3`
- OPAM steps:
  - `opam init --auto-setup`
  - `opam switch create 5.0.0`
  - `opam install --yes ocamlfind stdcompat pyml menhir parmap`

## Control Flow
1. Enable shell tracing and fail-fast semantics.
2. Force noninteractive APT behavior and assumed-yes installation.
3. Update package indexes and install all required OS packages.
4. Clone/build/install each tracing library and tool in its own subshell.
5. Initialize OPAM and create the `5.0.0` switch.
6. Install OCaml package dependencies required by the project build.

## Dependencies
- Ubuntu/Debian-style package manager and `sudo`.
- Internet access to package mirrors and upstream kernel Git repositories.
- OPAM package repositories and compiler availability for switch `5.0.0`.

## Integration Points
- This script is the canonical source hashed by `check-template-changed.py`.
- It defines the software state captured by `create-template.py` into the reusable CI template.
- The `build-and-test` job in `pipeline.yml` assumes this script has already produced a machine with working tracing and OCaml toolchains.

## Risks
- Uses `APT::Get::Assume-Yes` globally, which is convenient for CI but blunt.
- Pulls latest upstream trace tooling heads rather than pinned revisions, reducing reproducibility.
- Hardcoded OPAM switch version and dependency list may drift from project needs or package ecosystem changes.
- System-wide installs via `sudo make install` can complicate forensic debugging if builds fail midway.

## Test/Build Signals
- Template-preparation success is a prerequisite signal for the trace pipeline.
- The package list and OPAM dependencies show the expected build surface for Coccinelle with Python and parallelism support.
