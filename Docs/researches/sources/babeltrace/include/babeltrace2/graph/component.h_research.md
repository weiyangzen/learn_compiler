# Research: sources/babeltrace/include/babeltrace2/graph/component.h

Source group: `group-000002-0be9b68a4401`
Grouped report: `Docs/researches/groups/group-000002-0be9b68a4401_research.md`

## `sources/babeltrace/include/babeltrace2/graph/component.h`

- Purpose: public C API for graph component instances. It defines the three runtime component kinds (`bt_component_source`, `bt_component_filter`, `bt_component_sink`) plus the common `bt_component` view, with class/type queries, name/logging access, port access, and refcount helpers.
- Important symbols:
  - Type query: `bt_component_get_class_type()` plus inline helpers `bt_component_is_source()`, `bt_component_is_filter()`, `bt_component_is_sink()`.
  - Common access: `bt_component_borrow_class_const()`, `bt_component_get_name()`, `bt_component_get_logging_level()`.
  - Typed upcasts: `bt_component_source_as_component_const()`, `bt_component_filter_as_component_const()`, `bt_component_sink_as_component_const()`.
  - Typed port accessors: source exposes output ports only; sink exposes input ports only; filter exposes both, each by count, index, and name.
  - Lifetime helpers: `*_get_ref()`, `*_put_ref()`, and `*_PUT_REF_AND_RESET` / `*_MOVE_REF` macros for common, source, filter, and sink types.
- Dependencies/configuration:
  - Must be included through `<babeltrace2/babeltrace.h>` via `__BT_IN_BABELTRACE_H`.
  - Depends on `component-class.h`, `types.h`, and `logging.h`.
  - ABI-relevant use of `__BT_NOEXCEPT`, `__BT_UPCAST_CONST`, `bt_bool`, `bt_logging_level`, and opaque struct typedefs.
- Integration role: this is the core instance-facing graph API used after components are created by graph functions. It is the bridge between class-level definitions and runtime topology management.
- Risks:
  - Most returned objects are borrowed references whose validity is tied to the owning component lifetime.
  - Port-by-index calls require caller-side bounds discipline.
  - Port shape is type-specific; using the wrong typed API would be a contract violation.
  - Reference-move macros evaluate destination/source expressions multiple times in statement context; callers should pass simple lvalues.
- Study notes:
  - Components are explicitly non-constructible here; creation is delegated to graph APIs.
  - The file documents immutability of component name/logging level after graph insertion.
  - Fault model is mostly in `graph.h`; this header focuses on stable post-creation inspection and ownership.
