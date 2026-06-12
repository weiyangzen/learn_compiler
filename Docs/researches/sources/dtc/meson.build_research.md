# Research: sources/dtc/meson.build

## Purpose
This is the top-level Meson build definition for the DTC subtree. It configures compiler warnings, optional dependencies, version generation, library/tool targets, Python bindings, and tests.

## Important APIs/Data Structures
- Project declaration sets the version source, licenses, default warning policy, and library mode.
- `add_project_arguments()` installs warning flags and `FDT_ASSUME_MASK`.
- Dependency discovery covers YAML, Valgrind, Python, SWIG, Flex, and Bison.
- `util_dep` is the shared dependency object reused by DTC tools.
- `dtc_tools` gathers the created executables for later `override_find_program()` registration.

## Control Flow
The script first configures compiler flags and assumption-mask defines, then probes optional dependencies. It generates `version_gen.h` from `git describe`, enters `subdir('libfdt')`, constructs the shared utility dependency, and conditionally builds command-line tools when `tools` is enabled and `wheel_only` is false. Python bindings and tests are enabled only when their prerequisite options and dependencies are satisfied.

## Dependencies
This file depends on Meson features, the detected C compiler, external build tools, and project-local sources like `util.c`, lexer/parser generators, and the `libfdt` subdir.

## Integration Points
It orchestrates every source file in this subset: the `libfdt` library, the `dtc` compiler, helper tools like `fdtput` and `fdtoverlay`, and the optional Python bindings under `pylibfdt`.

## Risks
Feature availability changes significantly with environment detection, so builds can differ across systems. The generated version header depends on Git metadata being available. Optional toolchain pieces like Flex/Bison/SWIG are hard requirements once their corresponding feature paths are entered.

## Test/Build Signals
This file is itself the primary build signal for the subset. Successful `meson setup` and `meson compile` confirm dependency discovery, generated sources, and target wiring all remain coherent.
