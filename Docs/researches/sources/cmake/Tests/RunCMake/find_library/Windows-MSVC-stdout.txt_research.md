# Research: sources/cmake/Tests/RunCMake/find_library/Windows-MSVC-stdout.txt

## Purpose
This golden stdout file captures the expected normal console output for the `Windows-MSVC` scenario. It serves as an assertion surface for observable runtime or configure behavior.

## Important APIs/Data Structures
Important structures are textual assertions rather than callable APIs. Representative lines include: `-- STATIC_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/static\.lib'; -- MESON_STATIC_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/libmeson_static\.a'; -- RUSTC_IMPORT_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/rustc_import\.dll\.lib'`.

## Control Flow
The file itself does not execute logic. It models the ordered console events that the underlying scenario should emit on the successful path.

## Dependencies
Its primary dependency is the paired RunCMake scenario and the harness that compares expected versus actual output.

## Integration Points
It integrates as a golden artifact for the `Windows-MSVC` scenario and is consumed by the RunCMake harness rather than executed directly.

## Risks
Golden artifacts are brittle when diagnostics, logging format, or toolchain wording changes.

## Test/Build Signals
Representative expected lines: `-- STATIC_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/static\.lib'; -- MESON_STATIC_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/libmeson_static\.a'; -- RUSTC_IMPORT_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/rustc_import\.dll\.lib'`. File snapshot: -- STATIC_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/static\.lib' -- MESON_STATIC_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/libmeson_static\.a' -- RUSTC_IMPORT_LIBRARY='[^']*/Tests/RunCMake/find_library/Windows-MSVC/rustc_import\.dll\.lib'
