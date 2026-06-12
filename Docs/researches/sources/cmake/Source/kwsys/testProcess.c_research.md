# Research: sources/cmake/Source/kwsys/testProcess.c

## Purpose
`testProcess.c` is a large functional test harness for the C `kwsysProcess` API, covering normal exit, non-zero exit, timeout, crash detection, recursive process execution, heavy-output killing, polling, disowning, Ctrl+C handling, and process-group behavior.

## Important APIs/Data Structures
The file drives `kwsysProcess_New`, `Delete`, `SetCommand`, `SetTimeout`, `SetPipeShared`, `SetOption`, `Execute`, `WaitForData`, `WaitForExit`, `GetState`, `GetExitValue`, `GetExitException`, `GetExceptionString`, `GetErrorString`, `Kill`, `Interrupt`, and `Disown`. Expected behavior is encoded in arrays for states, exceptions, exit values, pipe sharing, output, delays, polling, repeat counts, process-group creation, and interrupt delays.

## Control Flow
The source serves both as parent harness and child payload. `main` interprets arguments to decide whether it should run one of the numbered child scenarios or act as the parent driver for that scenario. Child tests `test1` through `test10` and the `108/109/110` grandchild variants implement concrete behaviors such as sleeping, crashing, recursive spawning, endless output, detached grandchildren, and signal handling. The parent path builds a command line, then `runChild` and `runChild2` execute it, optionally poll or mirror output, optionally interrupt it, wait for termination, and compare the observed final state against the expected state matrix.

## Dependencies
The file depends on `Process.h`, `Encoding.h`, standard C library headers, and OS-specific headers such as `<windows.h>`, `<signal.h>`, and `<unistd.h>`. On Windows it also uses `CommandLineToArgvW` and wide-to-multibyte conversion to normalize argument handling.

## Integration Points
This is the dedicated end-to-end test for the kwsys process-management subsystem. It also interacts with encoding support on Windows through `kwsysEncoding_wcstombs`, and its signal tests exercise platform-specific process-group semantics that the library abstraction must normalize.

## Risks
The file is intentionally timing-sensitive. Timeouts, polling counts, sleep durations, and interrupt delays can produce flaky outcomes on slow or overloaded systems. Signal semantics also vary sharply by platform, especially for Ctrl+C propagation and detached or new-group children.

## Test/Build Signals
The test emits detailed stdout/stderr traces and returns non-zero if the observed state, exception, exit value, poll count, or loader/control behavior differs from the encoded expectation matrix. The `KWSYS_TEST_PROCESS_1_COUNT` environment variable is an explicit build-lab tuning hook for the resource-leak stress case.
