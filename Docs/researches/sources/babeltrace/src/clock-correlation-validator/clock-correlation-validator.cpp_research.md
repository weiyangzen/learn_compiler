# Research: sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.cpp

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.cpp`
Purpose: C/C++ bridge implementation of a validator that enforces cross-message clock-class correlatability rules, parameterized by graph MIP version.

Important symbols/configuration: helper predicates `clockClassHasKnownAndComparableIdentity()` and `clockClassHasKnownAndComparableOrigin()` switch behavior between MIP 0 (`uuid`, Unix epoch) and later MIPs (`name`+`uid`, known origin); `ClockCorrelationValidator::_validate()` updates or checks expectation state across `StreamBeginning` and `MessageIteratorInactivity` messages; C wrappers expose create/validate/destroy and translate `ClockCorrelationError` into C enum outputs plus optional actual/reference clock-class pointers.

Dependencies/integration/risk/study notes: depends on C++ `bt2` wrappers and the public C header; integration role is a reusable validator with a C ABI front; risk centers on strict state-machine behavior and the assumption that only two message types matter, with other types ignored by the public `validate()` wrapper.
