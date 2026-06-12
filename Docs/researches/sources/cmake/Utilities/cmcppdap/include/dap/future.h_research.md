# Research: sources/cmake/Utilities/cmcppdap/include/dap/future.h

## Purpose
This header provides a minimal `dap::future` / `dap::promise` pair used as an alternative to `std::future` and `std::promise`, specifically to avoid the TSAN false positives noted in the comments.

## Important APIs/Data Structures
The main data structure is `detail::promise_state<T>`, which holds the value, mutex, condition variable, and a `hasVal` flag. Public APIs are `future<T>::valid`, `get`, `wait`, `wait_for`, `wait_until`, and `promise<T>::set_value` plus `get_future`.

## Control Flow
Both `future` and `promise` share a `std::shared_ptr<State>`. A promise stores a result under lock, sets `hasVal`, and notifies all waiters. A future blocks on the same condition variable until `hasVal` becomes true, then either returns the stored value or reports `future_status::ready` / `timeout` from timed waits.

## Dependencies
The file depends on `<condition_variable>`, `<memory>`, and `<mutex>`, plus standard chrono types through template signatures.

## Integration Points
This header is a concurrency utility for cppdap internals and users that need a lightweight asynchronous result primitive compatible with the rest of the library’s thread-safety expectations.

## Risks
There is no exception transport, no broken-promise state, and no guard against calling `set_value()` multiple times. `future::valid()` only checks that the shared state pointer exists, not whether a value has been set, and the default member initializer means most futures start with allocated state immediately.

## Test/Build Signals
The repeated TSAN note is the main design signal: this file exists to work around sanitizer behavior in standard library implementations. Because it is header-only and templated, concurrency tests need to validate behavior at use sites rather than through separate compiled objects.
