# Research: sources/cmake/Source/CursesDialog/form/mf_common.h

## Purpose
`mf_common.h` is the small common internal header shared by the menu/form code. It centralizes low-level includes, error-reporting macros, hook invocation scaffolding, and the shared posted/in-driver status bits.

## Important APIs/Data Structures
- Error macros:
  - `SET_ERROR(code)` writes `errno`
  - `GET_ERROR()`
  - `RETURN(code)` returns after storing the error code in `errno`
- Shared status flags: `_POSTED`, `_IN_DRIVER`.
- Hook wrapper macro: `Call_Hook(object, handler)`, which sets `_IN_DRIVER` around callback execution.
- Build helpers: `MODULE_ID`, `INLINE`, `MAX_REGULAR_CHARACTER`.

## Control Flow
- The header itself defines no functions, but its macros shape control flow across the form subsystem:
  - public APIs often return through `RETURN(...)`
  - hook sites use `Call_Hook(...)` to bracket callbacks with re-entrancy state
  - `INLINE` expands to `inline` only when tracing is disabled and the compiler advertises inline support
- In debug builds, `TRACE` forcibly re-enables assertions by undefining `NDEBUG`.

## Dependencies
- Optionally includes `ncurses_cfg.h`, then standard C headers and `nc_alloc.h`.
- Exposes `errno` when `DECL_ERRNO` is set.

## Integration Points
- Nearly every form source here depends on `RETURN` for public error reporting.
- `frm_hook.c`, `frm_page.c`, `frm_post.c`, and `frm_driver.c` all rely on `Call_Hook` and `_IN_DRIVER`.
- `MAX_REGULAR_CHARACTER` is used by `form_driver` to distinguish printable data from request codes.

## Risks
- Error codes are pushed through `errno`, which is unusual for a library with rich return statuses; callers need to understand both channels.
- `Call_Hook` is a macro, so side effects in its arguments would be hard to reason about if introduced later.

## Test/Build Signals
- This header is foundational: if feature macros such as `USE_RCS_IDS`, `TRACE`, or `CC_HAS_INLINE_FUNCS` change, many compilation units change behavior.
- Regression checks should focus on hook re-entrancy guards and consistent `errno` setting across API failures.
