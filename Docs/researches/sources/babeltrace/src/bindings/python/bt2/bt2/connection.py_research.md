# Research: sources/babeltrace/src/bindings/python/bt2/bt2/connection.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/connection.py`
Purpose: immutable shared-object wrapper around a graph connection. Important symbols: `_ConnectionConst`, `downstream_port`, and `upstream_port`. Dependencies/integration: owns native refs through `native_bt.connection_get_ref/put_ref` and materializes related ports with `bt2_port._create_from_const_ptr_and_get_ref()`. Risks/study notes: tiny wrapper, but correctness relies on the port type constants matching upstream/output and downstream/input semantics.
