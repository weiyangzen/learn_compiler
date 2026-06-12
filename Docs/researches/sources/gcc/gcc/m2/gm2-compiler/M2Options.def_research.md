# Research: sources/gcc/gcc/m2/gm2-compiler/M2Options.def

## Purpose
`M2Options` is the central option/state registry for the GNU Modula-2 front end. It owns command-line-derived booleans, filenames, debug controls, dialect choices, checking modes, dump settings, and post-parse option finalization.

## Important APIs/data structures
The main data structure is the module-global `VAR` block containing dozens of compiler mode flags such as dialect selection (`Iso`, `Pim2/3/4`), runtime checks (`NilChecking`, `RangeChecking`, `ReturnChecking`), optimization/debugging switches, scaffold generation flags, dump filters, and reporting toggles. The API is a large setter/getter surface: dependency generation (`SetM`, `SetMM`, `SetMF`, `SetMQ`, `SetMT`, `GetDepTarget`), preprocessing and search setup (`SetCpp`, `CppArg`, `CppCommandLine`, `setdefextension`, `setmodextension`), diagnostics/debugging (`SetCompilerDebugging`, `SetM2DebugTraceFilter`, `SetM2Dump`, `OverrideLocation`), and cleanup/finalization (`FinaliseOptions`).

## Control flow
The intended flow is option parsing first, feature inference second, consumption everywhere else. Front-end command-line code sets raw flags and filenames through the setter API, some setters return booleans or integers to report accepted/derived values, and `FinaliseOptions` computes implied state once parsing is complete. After that, the rest of the compiler reads stable option state through getters or exported globals.

## Dependencies
The interface depends on `SYSTEM.ADDRESS` for C-style strings, `DynamicStrings.String` for owned dynamic strings, and `gcctypes.location_t` for source-location overrides. The API shape also reveals hidden dependencies on the preprocessor launcher, dump infrastructure, scaffold generation, and diagnostics formatting.

## Integration points
Almost every stage integrates here: the driver and option parser populate it; source search and preprocessing read path and extension settings; semantic passes read checking and dialect flags; quad/code generation read optimization and scaffold flags; diagnostics read formatting, keyword casing, and forced-location settings.

## Risks
This module is effectively global mutable state. Ordering matters: reading flags before `FinaliseOptions`, mixing raw globals with getters, or setting contradictory modes such as dialect and checking combinations can produce subtle behavior. The very broad interface also makes regression risk high when adding or changing options.

## Test/build signals
The definition provides strong structural signals for testing: setters/getters are grouped by subsystem, several setters return status values, and `FinaliseOptions` marks an explicit "parse complete" boundary. Build-time confidence should come from exercising dialect selection, dependency generation, dump flags, preprocessor command assembly, and location override behavior.
