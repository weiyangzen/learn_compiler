# Research: sources/dtc/.github/workflows/build.yml

## Purpose
Defines GitHub Actions CI for dtc across Linux containers and Windows/MSYS2, covering both the deprecated make flow and the Meson flow.

## Important APIs/Data Structures
- Workflow triggers on pushes to `main`/`ci` and pull requests to `main`.
- Concurrency group cancels superseded PR runs.
- Jobs: `build-make`, `build-meson`, and `build-windows`.
- Linux matrix spans `alpine`, `archlinux`, `fedora`, and `ubuntu` containers.
- Windows matrix spans `mingw32`, `mingw64`, `ucrt64`, and `clang64`.

## Control Flow
- Linux jobs check out code, run `./scripts/install-deps.sh`, then build and test with either `make` or Meson.
- Meson jobs enable Python and YAML options and dump `meson-logs/testlog.txt` on failure.
- Windows uses `msys2/setup-msys2`, installs toolchain and dependencies, then runs `meson setup -Dtools=true -Dtests=false build` followed by compile only.

## Dependencies
- GitHub Actions runners, container images, `actions/checkout@v4`, and `msys2/setup-msys2@v2`.
- External tools: make, Meson, Ninja, flex, bison, libyaml, swig, and Python setuptools tooling.

## Integration Points
- Shares dependency installation logic with other CI files through `./scripts/install-deps.sh`.
- Windows intentionally compiles without tests, distinguishing portability/build validation from runtime regression coverage.

## Risks
- Linux job duplication between make and Meson can drift.
- Windows disables tests, so regressions specific to tool behavior on that platform may compile successfully but still ship.
- Container tags like `latest` can introduce ambient churn.

## Test/Build Signals
- This is the clearest cross-platform build signal in the listed subset.
- Confirms Linux make, Linux Meson, and Windows Meson compilation; Linux paths also run the check/test suites.
