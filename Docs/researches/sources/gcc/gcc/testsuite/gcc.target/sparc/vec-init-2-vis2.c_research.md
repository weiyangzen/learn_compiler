# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/vec-init-2-vis2.c

## Purpose
This wrapper selects SPARC CPU/VIS options and runtime target requirements for `vec-init-2.inc`, validating that the shared vector-initialization test passes under the requested hardware level.

## Important APIs/Data Structures
Headers or helper sources: `vec-init-2.inc`.

## Control Flow
This wrapper has no local control flow. DejaGnu compiles and runs the translation unit produced by including `vec-init-2.inc`, so execution enters the included `main()` and shared helper routines.

## Dependencies
Source-level dependencies: `vec-init-2.inc`. Effective-target requirements: `ultrasparc_vis2_hw`. Key compiler options: `-mcpu=ultrasparc3 -O2`.

## Integration Points
Harness mode: `run `. Integration point: the wrapper delegates behavior to a shared `.inc` file and varies only the CPU/hardware requirement, so it ties one executable body to multiple VIS capability levels.

## Risks
Wrapper-only files can look trivial, but their CPU/hardware requirements are the actual contract; changing them can silently broaden or narrow coverage.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-mcpu=ultrasparc3 -O2`. Target gating: `ultrasparc_vis2_hw`.
