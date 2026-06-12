# Research: sources/gcc/gcc/cobol/lang-specs.h

## Purpose
`lang-specs.h` registers COBOL source suffixes with the GCC driver and defines the driver command template used to invoke the COBOL front end (`cobol1`) and assembler pipeline. It is a driver-spec configuration file, not general compiler logic.

## Important APIs/Data Structures
- File suffix table entries map `.cob`, `.COB`, `.cbl`, and `.CBL` to the internal language tag `@cobol`.
- The `@cobol` spec string expands into a `cobol1` invocation with forwarded GCC options and COBOL-specific switches.
- Forwarded options include preprocessing/search path flags (`%{D*}`, `%{I*}`, `%{include}`), syntax/diagnostic controls, dialect/source-format toggles, exception controls, charset settings, and many `-Wno-*` options for dialect/feature warnings.
- `%(invoke_as)` is appended when not in `-fsyntax-only` mode, connecting front-end output to the assembler stage.

## Control Flow
- GCC driver dispatch starts from file extension recognition, maps the file to `@cobol`, and then expands the associated command spec.
- The spec runs `cobol1` with GCC common options plus COBOL-specific flags, then conditionally invokes the assembler unless syntax-only compilation was requested.
- The file itself contains declarative data only; all runtime behavior comes from GCC's spec interpreter.

## Dependencies
- Depends on GCC driver spec machinery and the existence of a `cobol1` executable/front-end entry in the build.
- Assumes the warning/dialect options named in the spec are implemented by the COBOL front end and recognized by the surrounding GCC option tables.

## Integration Points
- Connects the COBOL front end to the top-level GCC driver, making these suffixes compile through the standard `gcc` entry point.
- Mirrors warning IDs and dialect controls defined elsewhere, especially the diagnostic inventory in `messages.cc` and option definitions in the COBOL language option files.
- Influences end-user CLI behavior directly; changing this file changes which options are passed through and which source extensions are recognized.

## Risks
- The spec string is long and manually curated. Missing an option here can make a valid front-end feature unreachable from the driver.
- `-Wno-*` forwarding is duplicated policy: it must stay aligned with the front end's diagnostic option table, or users get inconsistent behavior.
- Driver specs are easy to break with quoting or formatting mistakes and can fail in ways that only appear during end-to-end invocation, not unit-level testing.

## Test/Build Signals
- Build validation should include actual driver invocations for each registered suffix and for representative options like `-fsyntax-only`, dialect switches, include handling, and warning suppressions.
- Because the file is declarative and tightly coupled to GCC specs, failures are likely integration failures at compile-driver time rather than source-level unit failures.
- The many forwarded `-Wno-*` switches indicate smoke tests should verify the driver accepts and relays diagnostic controls without “unrecognized option” fallout.
