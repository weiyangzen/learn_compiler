# Research: sources/gcc/contrib/test_recheck

## Purpose
Reruns only unsuccessful DejaGnu tests by parsing `.sum` files and reconstructing the minimal `runtest` flags needed to target failing testcases.

## Important APIs/Data Structures
It uses an AWK program to gather testcase names per `.exp` file and emits shell assignments like `foo.exp="test1 test2"`. Variables such as `dry`, `files`, `dir`, `base`, and `amflags` control whether commands are shown or executed and how per-directory `Makefile` flags are included.

## Control Flow
After option parsing and AWK discovery, the script finds matching `.sum` files under the supplied paths, extracts failing/XPASS/UNRESOLVED/WARNING/ERROR cases grouped by driver `.exp`, prints the rerun command, and optionally executes `runtest --tool <base> <flags>` in the relevant testsuite directory.

## Dependencies
Requires a POSIX shell, `find`, `grep`, `sort`, one of `gawk`/`nawk`/`awk`, and `runtest`. It optionally queries `make` for `AM_RUNTESTFLAGS`.

## Integration Points
This is a focused retry helper for GCC testsuite debugging, sitting between raw `.sum` artifacts and a narrower rerun command.

## Risks
The AWK parser depends on standard DejaGnu summary formatting and may miss unusual output shapes. Because flags are reconstructed as shell text, quoting in testcase names or custom drivers could be fragile.

## Test/Build Signals
No separate tests are listed. The generated rerun commands and their ability to exercise only the targeted failing tests are the practical validation signal.
