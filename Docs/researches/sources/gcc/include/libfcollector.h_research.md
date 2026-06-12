# Research: sources/gcc/include/libfcollector.h

## Purpose
This header is the Fortran-facing companion to `libcollector.h`. It publishes a small Fortran `interface` block so Fortran code can call the collector's core sampling and experiment-control routines with the correct signatures.

## Important APIs/data structures
- `collector_sample(name)`: records a named sample, with `name` declared as `character(len=*), intent(in)`.
- `collector_pause()`: suspends data collection.
- `collector_resume()`: resumes data collection.
- `collector_terminate_expt()`: stops collection and closes the experiment.
- There are no custom types, enums, or structs; the file is purely a Fortran interface declaration.

## Control flow
There is no executable logic in the header. A Fortran unit that includes or otherwise consumes this interface gains explicit procedure signatures, then drives control flow by calling the declared collector routines at points of interest. The sequence implied by the comments is straightforward: sample named points, optionally pause and resume around regions that should be excluded, and terminate the experiment when collection should end.

## Dependencies
- Standard Fortran interface syntax only.
- Implicit dependency on a linked collector library that provides compatible entrypoints.
- The file is intentionally self-contained and does not import additional modules.

## Integration points
The header is an ABI bridge for mixed-language profiling deployments. It lets Fortran applications participate in the same collector-based experiments as C or C++ code, but only for the subset of APIs declared here. Compared with `libcollector.h`, it omits thread-specific controls and dynamic function registration, so integration is narrower and centered on coarse experiment lifecycle management.

## Risks
- The interface is a strict subset of the C API, which can lead to feature mismatch across mixed-language codebases.
- There is no visible binding annotation or name-mangling guidance in the file, so successful linkage depends on external build conventions.
- The header carries no error-reporting path; failed runtime linkage or unsupported calls will surface only at link or run time.

## Test/build signals
The main build signal is whether Fortran compilation accepts the interface block and links against the collector implementation. The minimal API surface reduces compile-time failure modes, but also means there are few static checks beyond argument shape for `collector_sample`. There are no embedded tests or conditional compilation hooks in the file itself.
