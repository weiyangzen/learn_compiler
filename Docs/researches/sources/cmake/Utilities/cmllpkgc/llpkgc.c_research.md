# Research: sources/cmake/Utilities/cmllpkgc/llpkgc.c

## Purpose
This file is the public wrapper layer around the generated `llpkgc` parser engine. It owns the stable API, the callback contract, parser lifecycle helpers, error reporting helpers, and the callback trampolines that the generated state machine invokes when lexical or structural events occur.

## Important APIs/Data Structures
- Lifecycle APIs: `llpkgc_init`, `llpkgc_reset`, `llpkgc_settings_init`, `llpkgc_execute`, and `llpkgc_finish`.
- Control/error APIs: `llpkgc_pause`, `llpkgc_resume`, `llpkgc_get_errno`, `llpkgc_get_error_reason`, `llpkgc_set_error_reason`, `llpkgc_get_error_pos`, and `llpkgc_errno_name`.
- Callback dispatch macros `CALLBACK_MAYBE` and `SPAN_CALLBACK_MAYBE` centralize null checks, callback invocation, and special handling for span-callback failures.
- The file manipulates `llpkgc_t` state fields inherited from `llpkgc__internal_t`, especially `settings`, `data`, `error`, `reason`, and `unfinished_`.

## Control Flow
- `llpkgc_init` zero-initializes parser state through `llpkgc__internal_init` and then attaches the caller-provided settings table.
- `llpkgc_reset` preserves `settings` and `data` across a full internal-state reinitialization, which makes the parser reusable without rebuilding client context.
- `llpkgc_execute` is a thin delegation layer to `llpkgc__internal_execute`, which does the actual incremental parse.
- `llpkgc_finish` is the main policy function. It inspects `unfinished_` to determine whether EOF is valid, whether buffered literal/value completion callbacks must still fire, or whether `PCE_UNFINISHED` should be returned. On success it ends with `on_pkgc_complete`.
- The `llpkgc__*` callback helpers are entry points from the generated parser engine. They update `unfinished_`, normalize callback errors, and forward parsed spans or structural events to user code.

## Dependencies
- Public API declarations from `llpkgc.h`.
- Generated engine entry points `llpkgc__internal_init` and `llpkgc__internal_execute` from `llpkgc__internal.c`.
- Shared internal state layout from `llpkgc__internal.h`.

## Integration Points
- User code configures a `llpkgc_settings_t` table, stores arbitrary context in `parser->data`, and then drives parsing with repeated `llpkgc_execute` calls followed by `llpkgc_finish`.
- The generated parser in `llpkgc__internal.c` does not know about end-user callbacks directly; it only calls the bridge functions implemented here.

## Risks
- Settings lifetime is caller-managed. `llpkgc_init` stores the pointer directly, so stack-allocated settings become a use-after-free hazard.
- `unfinished_` uses numeric sentinel states with implicit meaning, which is compact but harder to audit than an explicit enum.
- Callback error handling is asymmetric: span callbacks that return `-1` are rewritten to `PCE_USER` with a canned reason, while non-span callback paths rely on the callback's direct return value and any caller-supplied reason string.
- `llpkgc_pause` explicitly forbids pausing by direct method call inside user callbacks; callers must instead return `PCE_PAUSED`, so misuse can produce confusing behavior.

## Test/Build Signals
- This file is part of the `cmllpkgc` static library and is the public API surface most downstream tests would hit.
- The strongest behavior signals are incremental parsing across chunk boundaries, EOF handling for partially finished values, and user callback error/pause semantics.
- No standalone tests are declared in the listed sources, so validation depends on consumers exercising callback ordering and reset/reuse paths.
