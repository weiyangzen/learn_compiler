# Research: sources/gcc/gcc/ada/seh_init.c

## Purpose
`seh_init.c` provides GNAT support for Windows Structured Exception Handling. It maps native SEH faults to Ada exceptions and installs the appropriate low-level handler on supported Windows configurations.

## Important APIs/data structures
- `__gnat_map_SEH(EXCEPTION_RECORD*, const char **msg)` translates Windows exception codes into GNAT predefined exception IDs.
- `__gnat_install_SEH_handler(void *)` installs or stubs out the SEH handler depending on target.
- `__gnat_SEH_error_handler(...)` is the legacy stack-linked handler for non-64-bit-SEH cases.
- Imports predefined exception objects like `constraint_error`, `program_error`, `storage_error`, and `_abort_signal`.

## Control flow
`__gnat_map_SEH` switches on `ExceptionCode` and picks an Ada exception plus message. The access-violation case distinguishes likely stack overflow from generic bad access using alignment and `IsBadCodePtr`. Installation then diverges by platform:
- On Win64 with GCC-style pdata support concerns, the file may emit static unwind metadata in assembly and does nothing at runtime.
- On 32-bit Windows it links a handler into `fs:(0)` using caller-provided stack storage.
- On unsupported/non-Windows targets it exports a dummy no-op installer.

## Dependencies
- Uses Windows headers `<windows.h>` and `<excpt.h>` when applicable.
- Depends on `raise.h` and the Ada-side `Raise_From_Signal_Handler`.
- On 32-bit Windows it also uses internal `_global_unwind2`.

## Integration points
- Called during runtime startup when GNAT wants SEH coverage.
- Works with `raise-gcc.c` so mapped hardware exceptions can enter the Ada/GCC unwinding path.
- Provides predefined-fault mapping used by signal/exception conversion logic.

## Risks
- SEH handler registration is ABI- and architecture-specific; mistakes corrupt exception dispatch.
- The fault-to-Ada mapping is heuristic in places, especially access-violation vs stack-overflow classification.
- The Win64 static metadata trick must not conflict with toolchains that already emit per-function pdata.

## Test/build signals
- Build signals are successful compilation under 32-bit Windows, 64-bit Windows, Cygwin+SEH, and non-Windows stubs.
- Runtime signals include conversion of divide-by-zero, stack overflow, and access-violation faults into the expected Ada exceptions.
