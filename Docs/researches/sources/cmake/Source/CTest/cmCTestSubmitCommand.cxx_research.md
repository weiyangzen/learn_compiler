# Research: sources/cmake/Source/CTest/cmCTestSubmitCommand.cxx

## Purpose
This file implements the `ctest_submit` command-layer adapter. It parses script arguments, resolves submit-related configuration from the makefile/environment, validates parts/files, constructs a `cmCTestSubmitHandler`, and feeds any extra command outputs back into the script.

## Important APIs/Data Structures
- `SubmitArguments` comes from the header and is filled by argument parsers assembled in `InitialPass`.
- `InitializeHandler` configures submit URL or drop-site settings, TLS behavior, curl options, notes/extra-file generation, selected parts/files, retry settings, headers, and CDash-upload mode.
- `CheckArguments` validates part names and file existence.
- `ProcessAdditionalValues` exports the resulting build id through a script variable when requested.

## Control Flow
- `InitialPass` chooses one of two parser signatures: regular `PARTS`/`FILES` mode or `CDASH_UPLOAD`.
- `InitializeHandler` first resolves destination and transport configuration, with fallbacks from `CTEST_*` variables to `CMAKE_TLS_*` makefile variables and then to environment variables.
- It triggers notes-file generation and extra-file submission setup before allocating a `cmCTestSubmitHandler`.
- File and part selection logic intentionally distinguishes among default-all-parts, files-only, parts-only, and combined files+parts cases.

## Dependencies
- Depends on `cmArgumentParser`, `cmCTestSubmitHandler`, `cmMakefile`, `cmList`, `cmSystemTools`, and `cmValue`.
- Pulls submit transport configuration from both the makefile and environment.

## Integration Points
- Acts as the script-facing frontend to `cmCTestSubmitHandler`.
- Cooperates with `cmCTest` helpers for notes generation and extra-submit-file registration.
- Makes build id visible back to dashboard scripts through a user-specified variable name.

## Risks
- Configuration precedence is nontrivial; changing variable lookup order could alter long-standing dashboard behavior.
- `CheckArguments` removes invalid parts/files after emitting fatal errors, so parser/validation sequencing matters.
- CDash-upload mode is a distinct signature with incompatible options, which increases maintenance burden.

## Test/Build Signals
- Good regression targets include files-only submission, explicit parts selection, invalid part names, invalid files, TLS fallback precedence, and `BUILD_ID` variable propagation.
- The parser split between normal submit and `CDASH_UPLOAD` is a clear command-level contract.
