# Research: sources/gcc/config/bootstrap-time.mk

## Purpose
`bootstrap-time.mk` records compiler timing information during bootstrap and target builds.

## Important APIs/data structures
It appends `-time=$(shell pwd)/time.log` to `BOOT_CFLAGS` and `TFLAGS`.

## Control flow
Including the fragment simply adds a `-time=` output path based on the current working directory, causing compiler invocations to emit timing data into `time.log`.

## Dependencies
It depends on GCC supporting the `-time=` option and on the working directory being writable.

## Integration points
The fragment affects both bootstrap host compiler flags and target-library flags through `TFLAGS`.

## Risks
All timing output is funneled into one log path, so concurrent or multi-stage writes may need interpretation. Non-GCC tools in those flag paths could reject `-time=`.

## Test/build signals
The main signal is creation and growth of `time.log` during bootstrap.
