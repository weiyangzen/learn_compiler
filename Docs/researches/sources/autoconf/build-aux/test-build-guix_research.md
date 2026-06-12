# Research: sources/autoconf/build-aux/test-build-guix

## Purpose

`test-build-guix` is a narrow reproducibility and completeness smoke test for Autoconf inside a Guix container. It automates a fresh bootstrap, out-of-tree build, documentation build, and `distcheck` under a controlled tool environment.

## Important APIs/Data Structures

The script is intentionally tiny. Its meaningful state is `SHELL`, the `_build` directory, and the fixed command sequence `./bootstrap`, `../configure`, `make all info pdf dvi`, and `make distcheck`.

## Control Flow

The script runs with `set -ex`, resolves the actual shell from `command -v sh`, and if `/bin/sh` does not point to that shell it temporarily rewrites `/bin/sh` inside the container and re-execs itself. It then runs `./bootstrap`, clears or creates `_build`, enters that directory, runs `../configure`, builds the normal code and documentation outputs, and finally runs `make distcheck`.

## Dependencies

It depends on the Guix workflow described in its header comment, plus the tools listed in the project’s `manifest.scm`. It assumes write access to `/bin/sh` in the disposable container, a pristine Git checkout, and working bootstrap/build dependencies.

## Integration Points

This script is a maintainer-side verification hook rather than a normal build input. It validates the combined behavior of `bootstrap`, generated configure logic, documentation rules, and distribution checks in a clean environment.

## Risks

The script is destructive inside the container’s `/bin` because it replaces `/bin/sh` with a symlink to the manifest shell when they differ. That is acceptable in a disposable container but not outside it. It also assumes the checkout is clean enough that deleting `_build/*` is safe.

## Test/Build Signals

Its entire purpose is signaling: success means a clean Guix-container bootstrap, build, docs build, and `distcheck` all passed. Any failure in those stages surfaces immediately because of `set -e`. The explicit shell-reexec logic also helps catch environment mismatches that would otherwise hide shell-dependent failures.
