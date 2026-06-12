# Research: sources/gcc/gcc/config/rx/rx-opts.h

## Purpose
This header defines the RX backend's CPU-type enumeration used by option handling and target-specific decision logic.

## Important APIs/Data Structures
- The single data structure is `enum rx_cpu_types`, with members `RX600`, `RX610`, `RX200`, and `RX100`.

## Control Flow
There is no executable logic beyond the include guard. The file establishes a fixed enumeration that other target code can compare against.

## Dependencies
- The enum is intended for use by RX option parsing and builtin-selection logic, such as code that checks `rx_cpu_type`.
- No direct includes are required in this file.

## Integration Points
- CPU selection code, builtin-definition code, and hardware capability checks use this enum as their stable target identity vocabulary.
- The values directly matter to OS layers like `rx/linux.h`, which branches on `rx_cpu_type == RX610`.

## Risks
- Extending the enum without updating all switch sites elsewhere would create silent capability mismatches.
- The small set of CPU identifiers suggests the backend may compress multiple hardware families into one enum, which can become fragile over time.

## Test/Build Signals
- Compile-time use is the main signal: option parsing and target builtin code must still compile cleanly against the enum.
- Regression tests should cover per-CPU option behavior so newly added or reordered enum values do not change semantics accidentally.
