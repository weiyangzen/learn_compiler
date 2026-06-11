# Research: sources/babeltrace/src/ctf-writer/clock.h

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/clock.h`
Purpose: declares the runtime writer clock object and internal helpers.

Important symbols/configuration:
- `struct bt_ctf_clock` contains `base`, `clock_class`, and current `value`.
- Internal helpers: `bt_ctf_clock_get_value()` and `bt_ctf_clock_class_serialize()`.

Dependencies/integration:
- Includes private clock-class definition and metadata-context forward declaration.
- Bridges public `<babeltrace2-ctf-writer/clock.h>` API with private writer internals.

Risks:
- Runtime state is minimal; correctness mostly depends on clock-class invariants and external synchronization.
- `value` is `uint64_t` while some APIs accept `int64_t` time inputs, so callers rely on monotonic/non-negative semantics.

Study notes:
- This header makes clear that event timestamps are stored as a scalar clock value, not as wall-clock time.
