# Research: sources/dtc/pyproject.toml

## Purpose
This file defines the Python package metadata and build backend configuration for distributing `libfdt`'s Python bindings through `meson-python`.

## Important APIs/Data Structures
- `[build-system]` selects `mesonpy` and declares `meson-python` as the build requirement.
- `[project]` carries package identity, author, classifiers, Python version requirement, and dynamic versioning.
- `[tool.meson-python.args]` passes wheel-specific Meson setup arguments.

## Control Flow
There is no executable logic, but the wheel build path is explicitly steered toward `-Ddefault_library=static` and `-Dwheel-only=true`, which changes what Meson installs and how the extension links.

## Dependencies
It depends on `meson-python` as the PEP 517 backend and on the Meson files in this subtree to honor the supplied wheel-only arguments.

## Integration Points
This file connects the Python packaging ecosystem to the Meson build. It is the metadata entry point for building and publishing the `libfdt` Python package.

## Risks
The wheel configuration intentionally differs from a normal shared-library build, so packaging-only problems can hide from standard developer builds. Dynamic versioning also means packaging depends on the version information that Meson derives.

## Test/Build Signals
The strongest signal is a successful wheel or editable build through `pip`/`python -m build` using `meson-python`. Static linkage and wheel-only installation behavior are the important areas to validate.
