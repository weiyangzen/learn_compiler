# Research: sources/babeltrace/tests/bindings/python/bt2/test_clock_class.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_clock_class.py`
- Purpose: validates Python binding behavior for clock class creation and properties across MIP 0 and MIP 1.
- Important symbols: helper `_raises_in_comp_init()` and parametrized suite `TestClkClsAllMips`; repeated use of `comp_self._create_clock_class(...)` inside `utils.run_in_component_init(...)`.
- Coverage: default attributes, type validation for `name`/`description`/`frequency`/`precision`/`offset`/`origin`, origin exclusivity rules, cycle-to-ns conversion and overflow, user attributes, plus MIP-specific fields such as `uuid` for MIP 0 and `namespace`/`uid`/`accuracy`/custom `ClockOrigin` for MIP 1.
- Dependencies: `bt2`, `pytest`, `uuid`, local `utils`, and `bt2.value.MapValue`. Tests rely on component-init context to exercise creation rules.
- Integration role: this is effectively a compatibility matrix for clock class API semantics across message interchange protocol versions.
- Risks/study notes: assertions include exact exception types and often exact message substrings, so wording changes in validation paths can break tests without semantic regressions; MIP gating logic is a critical study point because fields intentionally change meaning/defaults between versions.
