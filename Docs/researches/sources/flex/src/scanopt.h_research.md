# Research: sources/flex/src/scanopt.h

## Purpose
This header exposes the reusable option-scanning API used by the flex driver. It defines the option-specification format, error codes, initialization flags, and opaque scanner handle used by `scanopt.c`.

## Important APIs/Data Structures
- Error enums:
  - `enum scanopt_err_t`
- Initialization flags:
  - `enum scanopt_flag_t`
- Option specification:
  - `struct optspec_t`
  - `typedef struct optspec_t optspec_t`
- Opaque scanner handle:
  - `typedef void *scanopt_t`
- Public functions:
  - `scanopt_init`
  - `scanopt_destroy`
  - `scanopt_usage`
  - `scanopt`

## Control Flow
1. Callers describe their option surface as an `optspec_t[]`.
2. `scanopt_init()` validates and preprocesses that table into an opaque scanner state.
3. Repeated `scanopt()` calls return semantic integer codes and optional argument strings.
4. `scanopt_usage()` can render help text from the same table.
5. `scanopt_destroy()` releases the scanner state.

## Dependencies
- Includes `flexdef.h`.
- Optionally includes `<ncurses.h>` when usage-printing support is enabled.
- Consumed directly by `options.h` and indirectly by `main.c`.

## Integration Points
- Provides the shared type contract between `options.c` and `scanopt.c`.
- Lets the rest of flex use a declarative argv model rather than hard-coded parser branches.

## Risks
- The API returns raw argument pointers into `argv`, so callers must not assume ownership or persistence beyond normal process lifetime semantics.
- `scanopt_t` is opaque but untyped as `void *`, so incorrect casting in implementations or users would not be compiler-checked.
- Conditional inclusion of `ncurses.h` means build configuration affects the capabilities of the usage-printer path.

## Test/Build Signals
- This header is compile-critical for the CLI stack.
- Builds without `NO_SCANOPT_USAGE` or without ncurses support exercise different declaration paths, so configuration-matrix coverage matters.
