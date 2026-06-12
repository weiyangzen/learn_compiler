# Research: sources/gcc/gcc/ada/s-oscons-tmplt.c

## Purpose
`s-oscons-tmplt.c` is the generator template used to build Ada package `System.OS_Constants` (`s-oscons.ads`). It emits a machine-readable stream of target constants, sizes, offsets, link names, and copied comments for GNAT runtime configuration.

## Important APIs/data structures
- Emission macros `CND`, `CNU`, `CNS`, `C`, `SUB`, `TXT`, and `CST`.
- `main()` is the generator entry point.
- Large sets of target constants covering files, termios, sockets, clocks, threads, directory entries, and MinGW/VxWorks specifics.
- Dual emission modes: inline-assembly markup by default, `printf`-based `NATIVE` mode for proprietary/native compiler workflows.

## Control flow
`main()` emits a structured sequence of records that `xoscons` later parses. Preprocessor conditions decide which headers and constants exist on the target. Within the function, the code proceeds section by section, computing values like `sizeof(...)`, field offsets, fallback constants when macros are missing, and string link names. Comments delimited in the template are preserved into the generated Ada spec, while the macro records provide the numeric payload.

## Dependencies
- Depends on many system headers: networking, termios, time, poll, pthread, directory, and Windows/VxWorks headers depending on target.
- Includes `gsocket.h` and `adaint.h`.
- Downstream depends on the external tool `xoscons` to transform emitted records into Ada source.

## Integration points
- Sits in the runtime build pipeline rather than the runtime itself.
- Defines ABI and OS constants consumed across GNAT runtime units, especially sockets, files, and tasking code.
- The generated `s-oscons.ads` becomes a foundational Ada package for target-specific bindings.

## Risks
- This file encodes many cross-platform fallback decisions; a wrong constant or offset can break low-level Ada bindings globally.
- Because output is consumed by tooling rather than directly compiled as a runtime service, regressions may appear only much later in the build or at runtime.
- Header feature-test macros materially affect the discovered API surface.

## Test/build signals
- Strong signals are successful end-to-end generation of `s-oscons.ads` and successful compilation of downstream runtime packages.
- Functional validation includes socket, termios, pthread, directory, and timing tests that rely on generated constants and structure sizes.
