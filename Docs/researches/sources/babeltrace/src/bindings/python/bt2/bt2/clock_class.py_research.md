# Research: sources/babeltrace/src/bindings/python/bt2/bt2/clock_class.py

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/clock_class.py`
- Purpose: Python wrapper types for clock classes and clock origins, layered on top of `native_bt`.
- Important symbols: value objects `ClockOffset`/`ClockOrigin`, sentinels `unix_epoch_clock_origin` and `unknown_clock_origin`, immutable `_ClockClassConst`, mutable `_ClockClass`, and MIP-gated accessors (`namespace`, `uid`, `accuracy`, `uuid`, `origin`).
- Dependencies/integration: depends on `bt2.utils`, `bt2.object`, `bt2.user_attributes`, `native_bt`, and Python `uuid`. It maps native properties/status returns into Pythonic properties and exceptions.
- Risks/study notes: API behavior changes by graph MIP version, enforced through `_check_mip_*`; callers must respect that some fields exist only in MIP 0 or >=1.
