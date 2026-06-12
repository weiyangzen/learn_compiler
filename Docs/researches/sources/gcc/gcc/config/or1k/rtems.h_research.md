# Research: sources/gcc/gcc/config/or1k/rtems.h

## Purpose
This small subtarget header overlays OR1K with RTEMS/Newlib-specific preprocessor and startup-file behavior. It does not redefine the base OR1K ABI; it only specializes OS identity and CRT object selection.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS`: defines `__rtems__`, `__USE_INIT_FINI__`, and the `system=rtems` builtin assertion.
- `RTEMS_STARTFILE_SPEC` and `RTEMS_ENDFILE_SPEC`: choose `crtbegin%O%s` and `crtend%O%s`.

## Control flow
There is no executable control flow. GCC consumes the builtins macro during preprocessing setup and uses the start/end-file specs during driver link command construction.

## Dependencies
- Assumes the base OR1K target header already supplies CPU-level configuration.
- Depends on GCC driver/spec processing and the existence of RTEMS CRT objects in the configured sysroot/toolchain.

## Integration points
- Works as an OS-layer override on top of `or1k.h`.
- Affects both front-end visible macros (`__rtems__`) and link-time startup/termination object selection.

## Risks
- Minimal file, but wrong CRT specs would break program startup or constructor/destructor handling.
- `__USE_INIT_FINI__` affects libc/headers expectations; drift from RTEMS runtime conventions would surface as build or startup issues.

## Test/build signals
- Typical signals are successful preprocessing of RTEMS-targeted code and successful link lines that pick the intended `crtbegin`/`crtend` objects.
- Integration tests would compile a trivial RTEMS OR1K program and inspect the builtins and startup objects passed by the driver.
