# Research: sources/coccinelle/parsing_cocci/Makefile

## Purpose
This Makefile is the build entry point for the `parsing_cocci` OCaml library. Its job is minimal: declare the library name and delegate the actual build rules to the shared library make infrastructure.

## Important APIs/Data Structures
- `LIBRARY=parsing_cocci`: names the build artifact or logical library unit.
- `include ../Makefile.library`: imports the common make rules used by sibling parser libraries.

## Control Flow
- GNU Make reads the local `LIBRARY` assignment first.
- The included `../Makefile.library` then consumes that variable to define targets, compilation rules, and possibly archive/install behavior.
- There is no local target override, so all behavior comes from the included shared ruleset.

## Dependencies
- `../Makefile.library`: the real build logic lives there.
- The entire `sources/coccinelle/parsing_cocci` OCaml source set depends on this file indirectly for library compilation.

## Integration Points
- This file integrates the `parsing_cocci` directory into the broader multi-library build layout used by the parent Coccinelle source tree.
- Any tooling that enumerates libraries by `LIBRARY` variables or shared include patterns will pick this directory up through the standard convention.

## Risks
- The file is intentionally thin, so correctness depends almost entirely on `../Makefile.library`.
- Renaming the library or moving the file hierarchy without updating the include path would break the directory build immediately.
- Because there are no local targets, directory-specific build customization must happen upstream or by extending this file.

## Test/Build Signals
- Successful build of the `parsing_cocci` library is the main signal.
- Failure to resolve `../Makefile.library` or mismatched shared-rule expectations will stop the build at make time.
- There are no explicit tests or phony validation targets in this file.

