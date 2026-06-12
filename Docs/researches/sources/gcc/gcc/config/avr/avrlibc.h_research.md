# Research: sources/gcc/gcc/config/avr/avrlibc.h

## Purpose
`avrlibc.h` overrides the default AVR driver specs when GCC is configured for AVR-LibC. Its role is narrowly focused: pick the right C runtime start files, device libraries, `libgcc`, and `libm` link ordering for AVR-LibC-based toolchains.

## Important APIs/Data Structures
- `LIB_SPEC`: links `-lc` for all MCUs except `avr1`, and appends the `%(avrlibc_devicelib)` subspec supplied by device specs.
- `LIBGCC_SPEC`: links `-lgcc -lm` for non-`avr1` targets.
- `STARTFILE_SPEC`: delegates to `%(avrlibc_startfile)`.
- `LINK_GCC_C_SEQUENCE_SPEC`: wraps `%G`, `LINK_LIBATOMIC_SPEC`, and `%L` in a linker group.

## Control Flow
- GCC's driver expands these macros while building the final link command.
- `STARTFILE_SPEC` and `LIB_SPEC` do not compute the device-specific pieces themselves; they expect those to be provided by generated specs files.
- The `LINK_GCC_C_SEQUENCE_SPEC` rewrite changes the order and grouping of runtime libraries during the final link step.

## Dependencies
- Depends on generated subspec names `avrlibc_startfile` and `avrlibc_devicelib`, which are emitted by [`gen-avr-mmcu-specs.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/gen-avr-mmcu-specs.cc) for device-specific specs files.
- Depends on default AVR spec wiring from [`specs.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/specs.h), since this file overrides selected macros rather than defining a full spec set from scratch.
- Assumes AVR-LibC implements some libgcc functionality in `libm`, as noted by the in-file PR54461 comment.

## Integration Points
- Integrated into the generated device-spec workflow: generated specs expose `*avrlibc_startfile` and `*avrlibc_devicelib`, and this header consumes them.
- Affects final driver behavior for `avr-gcc` links, especially startup objects and runtime library grouping.
- Interacts indirectly with [`driver-avr.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/driver-avr.cc), because the driver decides when device specs are present and whether device libs are suppressed.

## Risks
- If generated device specs omit the expected subspec names, link commands will break or use incomplete startup/runtime inputs.
- Library order is critical on embedded targets; changing `LIBGCC_SPEC` or the grouped sequence can cause unresolved symbols or different symbol-provider selection.
- The special `avr1` exclusions are easy to overlook and are likely ABI/toolchain compatibility constraints rather than optional cleanups.

## Test/Build Signals
- Build signal: no code here is executable by itself; correctness is visible in expanded driver specs and successful links.
- Good validation targets are link-command expansion tests for several `-mmcu=` values, especially `avr1` versus normal devices.
- AVR-LibC integration tests should verify chosen crt objects, presence/absence of `-l<device>`, and correct `-lgcc -lm` ordering.
