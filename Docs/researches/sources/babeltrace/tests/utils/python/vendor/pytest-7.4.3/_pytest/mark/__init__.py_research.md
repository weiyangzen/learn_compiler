# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/mark/__init__.py

Source group: `group-000058-055c27ac9814`
Grouped report: `Docs/researches/groups/group-000058-055c27ac9814_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/mark/__init__.py`
- Purpose: marker/selection frontend for `-k`, `-m`, `--markers`, parametrized `pytest.param`, and runtime global mark configuration.
- Important symbols/config:
  - Re-exports `Mark`, `MarkDecorator`, `MarkGenerator`, `ParameterSet`, `MARK_GEN`.
  - `param()` is the convenience wrapper for `ParameterSet.param`.
  - `pytest_addoption()` registers `-k`, `-m`, `--markers`, `markers` ini, and empty-parameterset policy ini.
  - `KeywordMatcher` and `MarkMatcher` implement expression evaluation targets.
- Dependencies/integration:
  - Uses `.expression.Expression` parser/compiler for `-k` and `-m`.
  - `pytest_collection_modifyitems()` deselects collected items by keyword then by mark expression.
  - `pytest_configure()` installs `config` into global `MARK_GEN` and validates empty-parameterset policy.
- Notable implementation details:
  - `KeywordMatcher.from_item()` matches item names, parent names, extra keywords, function `__dict__` keys, and marker names, all case-insensitively for substring matching.
  - `deselect_by_mark()` uses exact marker-name presence via `MarkMatcher`.
  - `pytest_cmdline_main()` short-circuits normal execution for `--markers` and prints configured marker help.
- Risks:
  - `-k` matching is broader than just test names because it includes markers and extra keywords; selection can surprise users.
  - Global mutation of `MARK_GEN._config` means configuration must be restored correctly in `pytest_unconfigure()`.
  - Invalid marker expressions/keyword expressions become `UsageError` via `_parse_expression()`.
- Study notes: selection logic is intentionally split between substring keyword matching and exact mark-name boolean expressions; read `KeywordMatcher.from_item()` to understand real `-k` semantics.
