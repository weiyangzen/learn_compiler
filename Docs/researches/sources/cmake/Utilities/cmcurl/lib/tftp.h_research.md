# Research: sources/cmake/Utilities/cmcurl/lib/tftp.h

## Purpose
Declares the public-facing protocol hook for curl's TFTP support and the negotiated block-size bounds used by callers and option validation logic.

## Important APIs/data structures
- `extern const struct Curl_protocol Curl_protocol_tftp;`: exported protocol descriptor consumed by curl's scheme registry.
- `TFTP_BLKSIZE_MIN` and `TFTP_BLKSIZE_MAX`: accepted block-size negotiation range, used to validate user settings and OACK parsing.
- The file intentionally avoids exposing internal packet/state structs; those remain private to `tftp.c`.

## Control flow
This header does not implement runtime control flow itself. Its role is compile-time wiring:
- When TFTP is enabled, translation units can refer to `Curl_protocol_tftp`.
- Callers and validators can use the block-size macros to constrain user input and protocol negotiation.

## Dependencies
- Includes `curl_setup.h` for platform and build configuration macros.
- Relies on `struct Curl_protocol` being declared before inclusion through the wider curl header graph.

## Integration points
- Included by `tftp.c` and by any registry code that needs the TFTP protocol descriptor.
- `TFTP_BLKSIZE_MIN` and `TFTP_BLKSIZE_MAX` are the policy constants that `tftp.c` enforces when parsing OACK replies or honoring `data->set.tftp_blksize`.

## Risks
- The header is intentionally minimal; any mismatch between these block-size macros and the implementation would create silent protocol incompatibilities.
- `Curl_protocol_tftp` is hidden when `CURL_DISABLE_TFTP` is set, so any caller that fails to respect the same guard would break conditional builds.

## Test/build signals
- Build gate: `#ifndef CURL_DISABLE_TFTP`.
- No tests or inline assertions are present here; correctness is validated by successful linkage against `tftp.c` and protocol-level tests elsewhere.
