# Research: sources/coccinelle/extra/flatpak/io.github.coccinelle.coccinelle.yaml

## Purpose
This Flatpak manifest defines how to build and package Coccinelle as a Flatpak application exposing the `spatch` command.

## Important APIs/Data Structures
- Application metadata: `app-id`, `runtime`, `runtime-version`, `sdk`, `command`.
- `sdk-extensions` includes OCaml tooling.
- `finish-args` grant filesystem access to the host and `/tmp`.
- A single `modules` entry builds the local project via `autotools`.

## Control Flow
Flatpak Builder uses this manifest to set up the Freedesktop SDK, extend `PATH` for the OCaml SDK extension, mount required filesystems, and run the repository root through the autotools build system. The resulting app exposes `spatch` as the entry command.

## Dependencies
It depends on the Freedesktop SDK 24.08, the OCaml SDK extension, and the local repository contents at `../..`.

## Integration Points
`install.txt` explicitly documents this Flatpak path as a way to avoid native dependency issues. The manifest packages the same codebase as the normal build, but under Flatpak’s runtime and permission model.

## Risks
The CLI-oriented filesystem permissions are intentionally broad (`--filesystem=host`), which is necessary for normal use but reduces sandbox strictness. Build assumptions also track the external Flatpak runtime ecosystem rather than just the repository.

## Test/Build Signals
The manifest is directly referenced by `install.txt` with a `flatpak-builder` command, which is the strongest build signal for this file. Successful Flatpak build validates packaging assumptions and autotools integration.
