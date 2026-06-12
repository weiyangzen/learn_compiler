# Research: sources/gcc/gcc/m2/mc-boot/GmcOptions.cc

## Purpose
`GmcOptions.cc` owns mc's process-wide option state. It parses argv, records output-language and code-generation flags, exposes getters for later phases, and can emit version/help text plus boilerplate GPL/LGPL header comments for generated files.

## Important APIs/Data Structures
- Global booleans such as `quiet`, `verbose`, `gccConfigSystem`, `ignoreFQ`, `scaffoldMain`, and `scaffoldDynamic` capture option state.
- Global `DynamicStrings_String` values such as `outputFile`, `cppProgram`, `cppArgs`, `summaryContents`, `projectContents`, `CReal`, `CLongReal`, and `CShortReal` capture string-valued settings.
- Main API: `mcOptions_handleOptions`, option getters, `mcOptions_writeGPLheader`, and small setters like `mcOptions_setDebugTopological`.
- Helper routines include `displayVersion`, `displayHelp`, `issueGPL`, `setLang`, `optionIs`, and type-normalization helpers for real types.

## Control Flow
`_M2_mcOptions_init` seeds defaults, including C output mode, stdout output, empty CPP command, and default real-type mappings. `mcOptions_handleOptions` walks `SArgs_GetArg` from index 1, routes dash-prefixed arguments to `handleOption`, and returns the first non-option argument as the source filename. Later compilation stages consume getters or call `mcOptions_writeGPLheader` when opening output files.

## Dependencies
It depends on `GSArgs` for argument iteration, `GmcSearch` for `-I` path injection, `Gdecl` for output-language selection, `GmcPrintf` for help/version text, `GDynamicStrings`/`GSFIO`/`GFIO` for string and file output, and libc wrappers for time and exit.

## Integration Points
This module is effectively the configuration hub for the rest of mc. `GmcPreprocess` reads the CPP command line, `GmcQuiet` checks the quiet flag, code generators query language and type preferences, and file emitters use the generated-license helpers.

## Risks
State is global and mutable, so ordering matters: callers must let `_M2_mcOptions_init` run before use. Several quoted-option slices look suspiciously offset (`--contributed` and `--project` use shorter slice starts than their match prefixes), which could preserve unwanted prefix characters. The automatic summary branch in `mcOptions_handleOptions` assigns `summaryContents` but leaves `summary` false, so the synthesized banner may never be emitted. The deprecated `--extended-opaque` option is accepted but only prints an ignore message, which can surprise callers relying on historical behavior.

## Test/Build Signals
The file is generated and wired through `_M2_mcOptions_init/_fini`. Build success depends on the runtime support libraries named in the includes and on all downstream modules observing the initialized globals. There are no local tests; useful verification signals are CLI parsing cases, header emission snapshots, and language-selection smoke tests.
