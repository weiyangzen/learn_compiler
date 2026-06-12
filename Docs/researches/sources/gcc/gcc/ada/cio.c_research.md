# Research: sources/gcc/gcc/ada/cio.c

## Purpose
Implements simple console I/O helpers used by GNAT Ada code, mainly for character and integer input/output and temporary-name compatibility on some VxWorks variants.

## Important APIs/Data Structures
- `int get_char(void)`, `int get_int(void)`: read one character or a decimal integer.
- `void put_int(int)`, `put_int_stderr(int)`: write integers to stdout/stderr.
- `void put_char(int)`, `put_char_stderr(int)`: write characters to stdout/stderr.
- VxWorks-only `char *mktemp(char *template)`: compatibility implementation.
- No custom data structures.

## Control Flow
- Each exported routine directly dispatches to the platform C runtime.
- `get_char` switches to `decc$getchar()` on VMS.
- `put_*` functions prefer `RtPrintf` on RTX and `fprintf` for integer output elsewhere; `fprintf(stdout, ...)` is used instead of `printf` because of buffering behavior noted for VxWorks.
- `mktemp` on VxWorks either synthesizes a name through `__gnat_tmp_name` or delegates to `tmpnam(NULL)` depending on RTP/VTHREADS mode.

## Dependencies
- `adaint.h` for GNAT runtime helpers like `__gnat_tmp_name`.
- `stdio.h`, `sys/stat.h`, and RTX or Windows headers when relevant.
- Platform macros `IN_RTS`, `__linux__`, `__vxworks`, `RTX`, `VMS`.

## Integration Points
- Ada packages that need trivial host-console operations call these symbols instead of binding directly to libc macros/functions.
- The VxWorks `mktemp` shim bridges missing or unsuitable host behavior for Ada temporary-file logic.

## Risks
- `get_int` uses unchecked `scanf(" %d", &x)` and does not surface parse errors.
- Behavior differs across VMS, RTX, GNU/Linux, and VxWorks, so regressions are most likely cross-platform.
- `mktemp` carries the usual temporary-name race concerns inherited from the underlying APIs.

## Test/Build Signals
- Object rule appears in the Ada GCC-interface makefile as `cio.o`.
- Useful validation is platform build coverage plus runtime smoke tests for stdin/stdout/stderr and VxWorks temp-name generation.
