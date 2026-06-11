# Research: sources/binutils-gdb/gprofng/src/DerivedMetrics.cc

Source group: `group-000466-5a4ce8440853`
Grouped report: `Docs/researches/groups/group-000466-5a4ce8440853_research.md`

## `sources/binutils-gdb/gprofng/src/DerivedMetrics.cc`
- **Purpose:** Implements a tiny derived-metric engine. Definitions are parsed into a small expression tree and later mapped/evaluated against metric vectors.
- **Important symbols/configuration:** Internal `definition` nodes with `name`, textual `def`, `op`, `arg1`, `arg2`, and `index`. Supported ops are only `opPrimitive` and `opDivide`.
- **Dependencies:** `DerivedMetrics.h`, `util.h`, `strings.h`.
- **Integration role:** Used by `DbeView::get_hist_data()` and metric-list setup so derived columns such as `CPI` or `IPC` can be requested while automatically pulling in base dependencies.
- **Risks:** Expression language is minimal; only division is parsed. `_username` is accepted by `add_definition()` but ignored in the implementation shown. No cycle/general-expression handling. `construct_map()` encodes mappings with sign tricks that are compact but non-obvious.
- **Study notes:** Key flow is `add_definition()` at startup, `construct_map()` to align requested metrics with definition indices, `get_dependencies()` to materialize hidden prerequisites, and `eval()` to fill derived values in place.
