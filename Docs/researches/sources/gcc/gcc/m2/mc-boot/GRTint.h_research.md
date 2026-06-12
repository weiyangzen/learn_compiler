# Research: sources/gcc/gcc/m2/mc-boot/GRTint.h

## Purpose
`GRTint.h` is the public interface for the runtime interrupt dispatcher implemented in `GRTint.cc`.

## Important APIs/Data Structures
It defines the callback wrapper `RTint_DispatchVector`, whose function receives `(vector_number, priority, arg)`. The exported API covers input/output/timer vector creation, timer rearming and querying, payload attachment, inclusion/exclusion in the pending set, blocking or polling `Listen`, and explicit `Init`.

## Control Flow
The header itself contains no logic, but its API makes the dispatcher model explicit: vectors are created first, configured or attached, then included in the active set and eventually serviced by `Listen`.

## Dependencies
It only adds `GSYSTEM.h` beyond the common generated scaffolding.

## Integration Points
Coroutine code, device/file-descriptor watchers, and timer-based scheduling all route through this interface. The callback ABI is the handoff point from event detection to higher-level dispatch logic.

## Risks
The API exposes vector numbers as plain integers and payloads as `void *`, so invalid handles or mismatched payload interpretation are runtime-only failures. Lifetime rules for created vectors are also absent from the declaration layer.

## Test/Build Signals
This header is a declaration-only build contract. Correctness depends on matching callback wrapper layout and on the implementation honoring the documented priority semantics.
