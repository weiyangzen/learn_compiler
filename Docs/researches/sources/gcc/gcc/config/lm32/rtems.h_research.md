# Research: sources/gcc/gcc/config/lm32/rtems.h

## Purpose
This header is a narrow OS overlay for LM32 targeting RTEMS on ELF. It adjusts preprocessor builtins for the RTEMS environment and explicitly falls back to the default GCC link sequence behavior.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS`: redefined to emit RTEMS-specific builtins and assertions.
- `LINK_GCC_C_SEQUENCE_SPEC`: undefined so the default sequence is used.

## Control Flow
- When GCC configures an LM32 RTEMS target, inclusion of this header overrides the generic OS builtin hook.
- `TARGET_OS_CPP_BUILTINS` defines:
  - `__rtems__`
  - `__USE_INIT_FINI__`
  - `system=rtems` assertion
- No runtime control flow exists; all effects occur during preprocessor setup and driver-spec composition.

## Dependencies
- GCC’s target configuration layer, which must include and honor `TARGET_OS_CPP_BUILTINS` and `LINK_GCC_C_SEQUENCE_SPEC`.
- RTEMS runtime conventions implied by `__USE_INIT_FINI__`.

## Integration Points
- Integrates with LM32 base target headers by layering OS-specific builtin definitions on top of the architecture configuration.
- Affects source compatibility for programs that gate behavior on `__rtems__` or `__USE_INIT_FINI__`.
- Link behavior is intentionally delegated back to GCC defaults instead of adding an RTEMS-specific link sequence here.

## Risks
- The file is intentionally minimal, so any RTEMS-specific linker/startup needs not encoded elsewhere will not be handled here.
- Defining `__USE_INIT_FINI__` bakes in an initialization/finalization convention; if the runtime changes, this macro could mislead consumers.
- Because it only undefines `LINK_GCC_C_SEQUENCE_SPEC` rather than redefining it, behavior depends on upstream defaults remaining suitable.

## Test/Build Signals
- Successful preprocessing for RTEMS-targeted builds should expose `__rtems__` and `__USE_INIT_FINI__`.
- GCC target configuration tests for RTEMS macro emission and default link sequencing would be the relevant validation path.
- The file has no executable logic or self-tests; build signals are purely configuration-time.
