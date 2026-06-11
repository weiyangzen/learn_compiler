# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_py39compat.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_py39compat.py`
- Purpose: compatibility shims for older `Distribution`/`EntryPoint` objects lacking newer helpers.
- Important symbols: `normalized_name()` falls back to `Prepared.normalize`; `ep_matches()` reconstructs `EntryPoint` if needed.
- Dependencies: lazy imports back into package root to avoid cycles.
- Integration role: lets `EntryPoints.select()` and unique distribution filtering work across mixed implementations.
- Risks: assumes legacy objects still expose enough shape (`name`, `value`, `group`, `metadata`) to reconstruct behavior.
- Study notes: this is the bridge between newer API expectations and older object layouts.
