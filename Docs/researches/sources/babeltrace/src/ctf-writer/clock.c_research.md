# Research: sources/babeltrace/src/ctf-writer/clock.c

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/clock.c`
Purpose: implements the public writer `bt_ctf_clock` wrapper around a `bt_ctf_clock_class`, current value tracking, and clock-class metadata serialization.

Important symbols/configuration:
- `bt_ctf_clock_create(name)` creates a clock plus a default 1 GHz clock class for backward compatibility and auto-generates a UUID.
- Most getters/setters delegate directly to clock-class functions.
- `bt_ctf_clock_set_time()` converts nanoseconds to clock cycles based on class frequency and enforces monotonic updates.
- `bt_ctf_clock_class_serialize()` emits CTF metadata `clock { ... }`.

Dependencies/integration:
- Depends on `clock-class.*`, writer metadata context, object lifetime helpers, and UUID generation.
- Used by stream classes/events through shared clock-class semantics and metadata output.

Risks:
- `bt_ctf_clock_set_time()` uses floating-point conversion for non-1GHz clocks; that can lose precision for large timestamps.
- Serializer prints signed `offset_s`/`offset` with `PRIu64` even though fields are `int64_t`; negative values would format incorrectly and the type mismatch is unsafe.
- Serialization assumes `clock_class->name` exists and accesses `name->str` directly.

Study notes:
- The old writer API exposes a “clock” object, but most real metadata behavior lives in the clock class.
- Monotonicity is enforced at write time, not just metadata-definition time.
