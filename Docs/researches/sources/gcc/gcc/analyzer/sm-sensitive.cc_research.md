# Research: sources/gcc/gcc/analyzer/sm-sensitive.cc

## Purpose
`sm-sensitive.cc` implements an experimental checker for tracking sensitive data exposure, especially writing sensitive values to output/logging functions. It is framed as a proof of concept rather than a complete secrecy analysis.

## Important APIs/Data Structures
- `sensitive_state_machine` uses two explicit states: `sensitive` and `stop`.
- `inherited_state_p()` returns `true`, so sensitivity propagates into subregions/derived values.
- `exposure_through_output_file` is the diagnostic type, capturing the argument tree and describing acquisition, propagation through calls/returns, and final exposure.
- `warn_for_any_exposure` is the central helper that checks whether an argument is currently `sensitive` and emits the diagnostic.

## Control Flow
- `on_stmt` inspects calls only.
- A call to `getpass` marks the lhs transition `start -> sensitive`, modeling password acquisition.
- Calls to `fprintf` and `printf` scan variadic arguments from index 1 onward and warn if any argument is sensitive.
- Calls to `fwrite` inspect the first argument and warn if it is sensitive.
- `can_purge_p` returns `true`, so this checker does not force retention for leak-like end-of-scope reasoning.

## Dependencies
- Uses `sm.h`, `pending-diagnostic.h`, and analyzer logging.
- Relies on generic call-name matching helpers such as `is_named_call_p`.
- Uses path event ids to mention where the sensitive value was first acquired.

## Integration Points
- Registered via `make_sensitive_state_machine(logger *)` and included in the default checker set by `sm.cc`.
- Path rendering integrates with generic call/return state descriptions so the final diagnostic can show cross-function propagation of sensitive values.

## Risks
- Source modeling is intentionally tiny: only `getpass` is treated as a sensitive source in the inspected implementation.
- Sink modeling is also narrow and stdio-focused; many other data exfiltration routes are unmodeled.
- Purge permissiveness and proof-of-concept scope make this checker lightweight but prone to missed flows rather than exhaustive secrecy tracking.

## Test/Build Signals
- Built only with `ENABLE_ANALYZER`.
- File comments explicitly describe the checker as experimental and proof-of-concept, which is a strong maturity signal.
- No local selftests were visible in the inspected sections, so validation likely comes from analyzer tests elsewhere.
