# Research: sources/cmake/Tests/CMakeLib/testStdIo.cxx

## Purpose
This file is an interactive/system-environment smoke test for the standard-IO abstraction layer under `cm::StdIo`. It checks stream kind detection, console behavior, and terminal attribute printing.

## Important APIs/Data Structures
- `cm::StdIo::Init()` and `cm::StdIo::Console` for setup.
- `cm::StdIo::In/Out/Err()` returning `cm::StdIo::Stream`.
- `cm::StdIo::TermKind` and `cm::StdIo::TermAttr` / `TermAttrSet`.
- `cm::StdIo::Print` for styled terminal output.
- Global flag `testConsoleStdIn` and usage string `kUsage`.

## Control Flow
- `testStdIo` initializes the subsystem, parses the optional `--stdin` flag, and rejects any other argument.
- `testStream()` prints the detected terminal kind for stdin/stdout/stderr.
- `testConsole()` optionally echoes a line from stdin and prints a UTF-8 sample on Windows.
- `testTerminal()` prints a matrix of foreground/background attribute combinations.
- All three helpers run via `runTests`.

## Dependencies
- `cmStdIoConsole.h`, `cmStdIoInit.h`, `cmStdIoStream.h`, `cmStdIoTerminal.h`.
- `cm/string_view` and `cmext/string_view`.
- `testCommon.h`.

## Integration Points
- Exercises the abstraction layer against the real runtime terminal instead of mocks.
- On Windows it specifically checks console-vs-VT100 branching and UTF-8 output handling.
- The optional stdin echo path allows manual validation of input plumbing.

## Risks
- This is partly environment-dependent: terminal kind, styling visibility, and stdin availability depend on how the test is launched.
- It is more of a smoke/manual test than a deterministic unit test because it prints state rather than asserting detailed terminal semantics.
- Unsupported arguments fail early, so harness invocation must match the expected CLI shape.

## Test/Build Signals
- Returns `1` on invalid CLI usage.
- Otherwise uses `runTests`; failures would come from the helpers returning `false`, though the current helpers mainly emit informational output and return `true`.
- Console output is the main diagnostic signal, especially for terminal-kind detection and styling inspection.
