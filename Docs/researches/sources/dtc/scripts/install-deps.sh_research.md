# Research: sources/dtc/scripts/install-deps.sh

## Purpose
This shell script bootstraps build dependencies for the DTC subtree on a small set of supported Linux distributions.

## Important APIs/Data Structures
- It sources `/etc/os-release` and branches on `$NAME`.
- Each branch invokes the distro-native package manager with the package set needed for compiling tools, `libfdt`, and optional Python/YAML features.

## Control Flow
The script exits early if `/etc/os-release` is unavailable. Otherwise it matches `$NAME` against Arch, Alpine, Fedora, or Ubuntu, runs the corresponding package-manager command sequence, and exits with an error for everything else.

## Dependencies
It depends on `/etc/os-release`, root-capable package manager commands (`pacman`, `apk`, `dnf`, or `apt`), and network/package-repository availability.

## Integration Points
This is a developer and CI convenience script, not part of the runtime product. The package lists reflect the dependencies declared in the Meson build files.

## Risks
The distro detection is strict string matching on `$NAME`, so derivatives or renamed distributions may fall into the unsupported path. The fallback error message says the OS name is not provided even when the real issue is unsupported OS, which weakens diagnostics.

## Test/Build Signals
There is no build artifact produced by this file. Its value is measured by whether a fresh machine can run it and then complete the Meson build successfully.
