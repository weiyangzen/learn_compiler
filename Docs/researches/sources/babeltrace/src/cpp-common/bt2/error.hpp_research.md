# Research: sources/babeltrace/src/cpp-common/bt2/error.hpp

Source group: `group-000012-b1f593924c86`
Grouped report: `Docs/researches/groups/group-000012-b1f593924c86_research.md`

## `sources/babeltrace/src/cpp-common/bt2/error.hpp`
- Purpose: C++ wrapper layer around libbabeltrace2 thread-local errors and structured error causes.
- Important symbols: `ErrorCauseActorType`, `ConstErrorCause` plus actor-specific subclasses, `UniqueConstError`, `ConstErrorIterator`, `takeCurrentThreadError()`, and `moveErrorToCurrentThread()`.
- Dependencies: relies on `BorrowedObject`, `ComponentClassType` from `component-class.hpp`, `CStringView`, `std::unique_ptr`, and the `bt_error*`/`bt_error_cause*` C APIs.
- Integration role: complements the exception-based API used throughout the wrapper layer. Catching `bt2::Error`/`MemoryError` is expected to be followed by taking the current thread error and inspecting its causes through this file’s types.
- Risks: downcasts to actor-specific cause wrappers are only assertion-guarded. Ownership is subtle: `UniqueConstError` assumes exclusive responsibility for a `bt_current_thread_take_error()` result and can be desynchronized if raw C ownership APIs are used manually. Visible API mismatch: `ConstMessageIteratorErrorCause::componentOutputPortName()` returns `bt_error_cause_message_iterator_actor_get_component_name(...)`, duplicating `componentName()`.
- Study notes: the iterator/proxy types are just convenience over `error[i]`. The important mental model is “exception type signals failure category; thread-local error carries detailed causes”.
