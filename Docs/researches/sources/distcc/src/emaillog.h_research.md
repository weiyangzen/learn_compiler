# Research: sources/distcc/src/emaillog.h

## Purpose
- Declares the email-log interface for distcc components that want to queue files for later diagnostic mail delivery.

## Important APIs/Data Structures
- `dcc_please_send_email()`, `dcc_setup_log_email()`, and `dcc_maybe_send_email()` define the lifecycle: request, initialize, and conditionally send.
- `dcc_add_file_to_log_email(const char *description, const char *fname)` is the only API that carries payload metadata.
- No structs or constants are defined here; this header is a thin contract.

## Control Flow
- Declarative only. Callers are expected to set up email logging, add artifacts, and trigger deferred sending elsewhere.

## Dependencies
- No local includes in this header.
- Runtime behavior is entirely provided by an unlisted implementation.

## Integration Points
- Intended to be included by client or server paths that collect failure artifacts.
- The `description` plus file path signature suggests integration with trace/log subsystems and temporary-file management.

## Risks
- Ownership and lifetime rules for `fname` are not documented here.
- Email behavior is opaque from this file alone, so callers cannot infer failure handling or privacy constraints.

## Test/Build Signals
- Header-only surface with four exported symbols.
- Build success for this file mostly means matching declarations against the corresponding implementation during compilation/linking.
