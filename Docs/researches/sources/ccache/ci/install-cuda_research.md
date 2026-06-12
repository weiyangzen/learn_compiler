# Research: sources/ccache/ci/install-cuda

## Purpose
This CI helper installs a specific CUDA command-line toolchain and `libcurand` development package on Ubuntu-based GitHub runners.

## Important APIs/Data Structures
- Required environment input: `CUDA`.
- Helper function: `retry()` retries commands up to three times.
- External tools: `wget`, `dpkg`, `apt-get`, `nvcc`, and the GitHub Actions `GITHUB_PATH` file.

## Control Flow
It downloads NVIDIA’s keyring package, installs it, updates apt metadata, derives the package prefix from the requested CUDA version, installs the matching command-line and library packages, cleans apt state, checks `nvcc --version`, and appends the CUDA `bin` directory to `GITHUB_PATH`.

## Dependencies
It requires sudo-capable Ubuntu runners, network access to NVIDIA package repositories, and a `CUDA` version string whose first four characters match package naming conventions.

## Integration Points
- Used by CI jobs that need NVCC coverage.
- Supports compiler-argument handling paths in ccache that care about CUDA/NVCC behavior.

## Risks
The script is tightly coupled to Ubuntu 20.04 repository URLs and NVIDIA package naming. Version parsing with `${CUDA:0:4}` also assumes a stable `major.minor` format.

## Test/Build Signals
Successful package installation and a working `nvcc --version` call are the built-in validation signals.
