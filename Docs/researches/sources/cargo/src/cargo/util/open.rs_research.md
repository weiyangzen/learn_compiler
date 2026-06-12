# Research: sources/cargo/src/cargo/util/open.rs

## Purpose
This module opens documentation files or URLs with a user-configured browser or the system default opener.

## Important APIs/Data Structures
- `open(path, gctx) -> CargoResult<()>` is the sole public API.
- It optionally consumes `doc.browser` as `PathAndArgs`.

## Control Flow
- The function first looks up Cargo config `doc.browser`, then `$BROWSER`, and finally falls back to `opener::open`.
- It prints an `Opening` status with shell hyperlink support before attempting launch.
- If an explicitly chosen browser command fails to spawn, it warns but does not fail the overall operation.
- If the system opener path fails, it formats the warning through `crate::display_warning_with_error`.

## Dependencies
- Uses `GlobalContext`, `CargoResult`, `PathAndArgs`, `std::process::Command`, and the `opener` crate.

## Integration Points
- Invoked by documentation-oriented commands where Cargo wants to open rendered docs or related resources.

## Risks
- Browser launching is best-effort; failures are warned, not propagated, once the function reaches a launcher path.
- User-provided browser commands come directly from config/env and are trusted as executable paths.

## Test/Build Signals
This file has no local tests. Behavior is largely environment-dependent and exercised through integration usage.
