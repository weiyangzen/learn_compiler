# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-fp-int-inexact-c23.c

## Purpose
Acts as a C23-specific wrapper around the shared floating-point inexact test logic. Its job is to verify that C23 mode enables the `-fno-fp-int-builtin-inexact` behavior by default.

## Important APIs/Data Structures
The file itself only contains DejaGnu directives and `#include "builtin-fp-int-inexact.c"`. All runtime logic, helper macros, and exception checks come from that included implementation file.

## Control Flow
Compilation effectively substitutes the contents of `builtin-fp-int-inexact.c` under different front-end options. The resulting program runs the shared `main_test` path that executes builtin rounding operations and checks `FE_INEXACT`.

## Dependencies
Dependencies are inherited from the included file: `<fenv.h>`, `fetestexcept`, builtin rounding functions, and `fenv_exceptions` target support. The key local dependency is `-std=c23`, which changes the expected compiler behavior.

## Integration Points
This wrapper integrates the shared regression with the C23 language mode, so the same behavioral oracle can validate both the explicit option form and the language-default form.

## Risks
Because the file is only a wrapper, any confusion comes from include-level indirection: behavior changes can originate in either the C23 front end or the shared implementation. If the inclusion model changes, the report path still has to stay in sync with the included source.

## Test/Build Signals
`dg-do run` plus `dg-require-effective-target fenv_exceptions` means the final executable must run and observe no unexpected inexact exception. The primary signal unique to this wrapper is that no extra option beyond `-std=c23` is needed.
