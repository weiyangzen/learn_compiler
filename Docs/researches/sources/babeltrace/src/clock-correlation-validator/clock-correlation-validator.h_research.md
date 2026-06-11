# Research: sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/clock-correlation-validator/clock-correlation-validator.h`
Purpose: public C API for the clock-correlation validator component.

Important symbols/configuration: opaque `bt_clock_correlation_validator`; `enum bt_clock_correlation_validator_error_type` enumerates precise mismatch cases; exported create/validate/destroy functions use `BT_NOEXCEPT`.

Dependencies/integration/risk/study notes: ABI-facing header bridging C callers to a C++ implementation; error enum is detailed enough for diagnostics without exposing implementation classes.
