# Research: sources/distcc/src/ncpus.c

## Purpose
- Detects the number of CPUs available on the current system, with multiple platform-specific implementations.

## Important APIs/Data Structures
- Exports `dcc_ncpus(int *ncpus)`.
- Contains separate implementations selected by platform feature macros, using `pstat_getdynamic`, VMS module info, `sysctl`, or `sysconf`.

## Control Flow
- At compile time one platform branch is selected.
- The chosen branch queries the OS for processor count, stores the result in `*ncpus`, and falls back to `1` while logging on error.

## Dependencies
- Depends on `exitcode.h` and trace logging for consistent failure reporting.
- System dependencies vary widely by platform and are guarded with feature macros.

## Integration Points
- Provides a sizing primitive likely used by scheduling or daemon startup code to pick default parallelism.

## Risks
- Cross-platform branches can drift because most environments only exercise one implementation regularly.
- Some APIs may report configured CPUs rather than online CPUs depending on platform.

## Test/Build Signals
- Portability-focused module where compile coverage across OS variants matters as much as runtime behavior.
- The fallback-to-1 logic is a strong signal that resilience is prioritized over perfect accuracy.
