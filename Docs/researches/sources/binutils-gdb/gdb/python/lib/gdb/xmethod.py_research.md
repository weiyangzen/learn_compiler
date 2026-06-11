# Research: sources/binutils-gdb/gdb/python/lib/gdb/xmethod.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/xmethod.py`
- Purpose: core Python API for xmethods: descriptors, matchers, workers, a simple regex-based matcher helper, and registration.
- Important symbols/config: `XMethod`, `XMethodMatcher`, and `XMethodWorker` define the user-extensible interfaces; `SimpleXMethodMatcher` packages regex class/method matching and a callable worker; `register_xmethod_matcher` validates matcher shape, enforces per-locus uniqueness, and prepends to `locus.xmethods`.
- Dependencies/integration/risks: integrates with GDB’s xmethod lookup machinery and with command/xmethod.py for info/toggling; matcher validation is interface-level only, and enabled-method semantics rely on matcher implementations honoring their `methods` table.
