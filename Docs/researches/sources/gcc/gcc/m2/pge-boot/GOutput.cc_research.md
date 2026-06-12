# Research: sources/gcc/gcc/m2/pge-boot/GOutput.cc

## Purpose
This file implements the bootstrap output abstraction that can write to stdout, a file, or an internal `DynamicStrings` buffer.

## Important APIs/data structures
- Global state: `stdout_`, `outputFile`, and `buffer`.
- `Output_Open` special-cases `"<stdout>"` and `"-"` to bind to `FIO_StdOut`.
- Character and string output are split across `Output_Write`, `WriteString`, `WriteS`, `KillWriteS`, `WriteKey`, `WriteLn`, and `WriteCard`.
- Buffer mode is controlled through `Output_StartBuffer` and `Output_EndBuffer`.

## Control flow
- `_M2_Output_init` initializes output to stdout with no active buffer.
- `Open` binds a file handle either to stdout or to a newly opened writable file.
- When `buffer == NULL`, `Write` and `WriteString` forward directly to `FIO`; when buffer mode is active, they append to the in-memory `DynamicStrings_String`.
- `StartBuffer` resets any prior buffer contents and begins capture; `EndBuffer` returns the captured string and disables capture.

## Dependencies
- `GFIO.h` and `GSFIO.h`
- `GStrLib.h`, `GNameKey.h`, `GNumberIO.h`, `GASCII.h`
- `GDynamicStrings.h`

## Integration points
- `WriteKey` depends on `GNameKey` for reverse lookup.
- `WriteCard` depends on `GNumberIO` for formatting.
- Any bootstrap component that needs either direct file output or string capture can share this abstraction.

## Risks
- `Output_WriteS` and `Output_KillWriteS` always write through `SFIO_WriteS(outputFile, s)` and do not honor the active in-memory buffer, unlike `Write` and `WriteString`. That creates inconsistent capture semantics across the API surface.
- `Output_Close` always closes `outputFile`, including stdout-backed output, which may be undesirable depending on `FIO` semantics.
- File-open success is only reported at `Open` time; later write errors are not surfaced.
- Global mutable state makes output redirection process-wide and non-thread-safe.

## Test/build signals
- The mismatch between buffered and unbuffered behavior is the highest-value regression target.
- The generated `_init` hook sets explicit defaults, so tests can assume stdout and no buffer unless a caller changes them.
- This file is a narrow abstraction over other runtime modules, so failures may reflect integration issues rather than formatting bugs inside `GOutput` itself.
