# Research: sources/gcc/gcc/m2/mc-boot/GmcPreprocess.cc

## Purpose
`GmcPreprocess.cc` conditionally runs the C preprocessor over an input module before compilation. If preprocessing is disabled, it returns the original filename unchanged; otherwise it generates a temporary `.cpp` file, invokes the configured command, and arranges cleanup at process termination.

## Important APIs/Data Structures
- Public API: `mcPreprocess_preprocessModule`.
- Internal state: `listOfFiles`, an `alists_alist` of temporary filenames scheduled for deletion.
- Helpers: `makeTempFile`, `onExitDelete`, `removeFile`, and `removeFiles`.

## Control Flow
Initialization allocates `listOfFiles` and registers `removeFiles` through `M2RTS_InstallTerminationProcedure`. `mcPreprocess_preprocessModule` asks `mcOptions_getCppCommandLine` for a configured command. If the string is empty or null-equivalent, it returns the input filename. Otherwise it builds `commandLine = "<cpp> <filename> -o <tempfile>"`, optionally prints it when verbose mode is enabled, executes `libc_system`, aborts on failure, and returns the temp path after recording it for cleanup.

## Dependencies
The module depends on `GmcOptions` for CPP and verbosity settings, `GmcPrintf` for progress/error output, `GDynamicStrings` for command construction, `Galists` for temporary-file tracking, libc wrappers for `system`/`unlink`, and `M2RTS` for exit-hook registration.

## Integration Points
This is the handoff between option parsing and lexing/parsing. Upstream code can always pass the returned filename into the lexer without knowing whether preprocessing occurred. Cleanup is integrated with the runtime termination sequence rather than with a specific compile phase.

## Risks
The temporary filename is a fixed `/tmp/mctemp.cpp`, so concurrent runs or repeated invocations in one process can collide and overwrite each other. Filenames are concatenated into a shell command without quoting, which makes spaces and shell metacharacters unsafe. Cleanup only happens via the installed termination hook, so abnormal exits can strand temp files.

## Test/Build Signals
The file contains explicit runtime hooks `_M2_mcPreprocess_init/_fini` and assumes the Modula-2 runtime honors termination procedures. There are no dedicated tests here; meaningful signals are preprocessing-on/off CLI runs, verbose command echoing, and failure handling when `cpp` exits nonzero.
