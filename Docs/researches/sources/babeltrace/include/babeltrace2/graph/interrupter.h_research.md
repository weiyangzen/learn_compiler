# Research: sources/babeltrace/include/babeltrace2/graph/interrupter.h

Source group: `group-000002-0be9b68a4401`
Grouped report: `Docs/researches/groups/group-000002-0be9b68a4401_research.md`

## `sources/babeltrace/include/babeltrace2/graph/interrupter.h`

- Purpose: shared cancellation/interruption primitive for graph execution and query execution, modeled as a single boolean state.
- Important symbols:
  - Opaque type: `bt_interrupter`.
  - Creation: `bt_interrupter_create()`.
  - State ops: `bt_interrupter_set()`, `bt_interrupter_reset()`, `bt_interrupter_is_set()`.
  - Lifetime helpers: `bt_interrupter_get_ref()`, `bt_interrupter_put_ref()`, `BT_INTERRUPTER_PUT_REF_AND_RESET`, `BT_INTERRUPTER_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Depends only on `types.h`.
- Integration role:
  - Shared between producer/consumer threads or signal handlers and long-running library operations.
  - `graph.h` uses it for cooperative interruption of sink/message-iterator execution loops.
- Risks:
  - This header specifies semantics, not concurrency guarantees; thread-safety details are not visible here and should not be assumed beyond documented intended use.
  - Multiple interrupters combine via logical OR at the graph/query level, so “resetting one” may not clear effective interruption if another remains set.
  - Borrowed default interrupters from owning objects must not outlive those owners.
- Study notes:
  - The API is intentionally minimal and side-effect free beyond state changes.
  - “AGAIN” is the expected interruption-facing status convention across related APIs.
