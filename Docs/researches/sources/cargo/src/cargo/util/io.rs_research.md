# Research: sources/cargo/src/cargo/util/io.rs

## Purpose
This file provides a single defensive `Read` adapter that turns "exactly hit the read cap" into an error instead of a silent EOF.

## Important APIs/Data Structures
- `LimitErrorReader<R>` wraps `std::io::Take<R>`.
- `LimitErrorReader::new(r, limit)` constructs the capped reader.

## Control Flow
- Reads are delegated to the inner `Take<R>`.
- If the inner read returns `Ok(0)` while the remaining limit is also `0`, the wrapper reports `io::ErrorKind::Other` with `"maximum limit reached when reading"`.
- Otherwise it forwards the underlying read result untouched.

## Dependencies
- Uses only standard `std::io::{Read, Take}`.

## Integration Points
- Re-exported privately from `util/mod.rs` as `LimitErrorReader`, which suggests internal callers use it to protect deserialization or network/body reads against oversized inputs.

## Risks
- The error kind is generic (`Other`), so callers need to match the message or treat all read failures similarly.
- Hitting the exact configured limit is considered an error by design, which differs from a normal EOF interpretation.

## Test/Build Signals
This file has direct tests for under-limit success and over-limit failure, including a panic-on-unwrap path that confirms the custom error is emitted.
