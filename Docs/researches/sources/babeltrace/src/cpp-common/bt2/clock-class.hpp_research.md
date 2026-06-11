# Research: sources/babeltrace/src/cpp-common/bt2/clock-class.hpp

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/cpp-common/bt2/clock-class.hpp`
- Purpose: C++ wrapper for mutable and const `bt_clock_class` objects, with fluent setters, typed getters, identity/origin views, and exception-based error handling.
- Important symbols/configuration: `CommonClockClass<LibObjT>`, aliases `ClockClass`/`ConstClockClass`, `ClockOffset`, `ClockOriginView`, ref traits in `internal::ClockClassRefFuncs`, `Shared` ownership adapter, and methods covering frequency, offset, precision, accuracy, origin, namespace/name/uid, description, UUID, user attributes, graph MIP version, and cycles-to-ns conversion.
- Dependencies/integration: binds directly to the C API in `<babeltrace2/babeltrace.h>`, uses `SharedObject`, `value.hpp`, `identity-view.hpp`, `bt2c::CStringView`, `bt2c::UuidView`, and throws `MemoryError`/`OverflowError`.
- Risks: mutating methods are SFINAE-like only through `static_assert`, so misuse shows up at compile time; setters throw on memory error while many getters are `noexcept`, so API style is mixed but deliberate.
- Study notes: `origin()` is modeled as a separate view over the same clock class; `hasSameIdentity()` and free `isSameClockOrigin()` distinguish general identity from Unix-epoch equivalence semantics.
