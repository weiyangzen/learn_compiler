# Research: sources/gcc/gcc/config/or1k/elf.h

## Purpose
This header defines the bare-metal/newlib-style driver specs for the OpenRISC (`or1k`) ELF target, covering default libraries, linker mode flags, and startup/termination objects.

## Important APIs/data structures
- `LIB_SPEC` links a grouped set of libraries: `-lc`, `-lor1k`, and a board library selected by `%{mboard=*:-lboard-%*; :-lboard-or1ksim}`.
- `LINK_SPEC` forwards common linker mode options (`-static`, `-shared`, `-symbolic`, `-rdynamic`) and fixes the entry point at `0x100`.
- `STARTFILE_SPEC` selects `crt0.o` and `crtbegin.o`.
- `ENDFILE_SPEC` selects `crtend.o`.

## Control flow
There is no runtime control flow. GCC driver spec expansion uses these macros to build the final linker command for OR1K ELF targets:
- library selection chooses a board support library from `-mboard` or defaults to `or1ksim`
- link mode flags are passed through conditionally
- start/end files frame the link with the expected CRT objects

## Dependencies
- Standalone macro header; it expects inclusion within the OR1K target configuration stack where `LIB_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC` are meaningful GCC driver macros.

## Integration points
- Forms the linker/startup policy for OpenRISC ELF/newlib targets.
- Likely sits alongside broader OR1K machine-definition files, with this header focusing only on driver specs rather than code generation.

## Risks
- Hard-coding `--entry=0x100` assumes the expected OR1K ELF startup layout; different boot environments would need an override.
- The default board library `-lboard-or1ksim` bakes in a simulator-centric assumption that may not fit all embedded deployments.

## Test/build signals
- Build signal is successful link-spec expansion in OR1K ELF toolchain builds.
- Behavioral signals would come from linker command tests or successful bare-metal OR1K links with and without `-mboard=...`.
