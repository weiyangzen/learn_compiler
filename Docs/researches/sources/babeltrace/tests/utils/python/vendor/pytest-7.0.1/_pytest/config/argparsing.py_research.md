# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/argparsing.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/config/argparsing.py`
Purpose: pytest’s argparse wrapper layer. It preserves pytest’s legacy option-group behavior, ini registration, and custom error/help formatting on top of `argparse`.

- Important symbols: `Parser` owns option groups and ini declarations; `OptionGroup` partitions help output and enforces short-option policy; `Argument` normalizes option metadata and old optparse-style types; `MyOptionParser` converts parse failures into `_pytest.config.exceptions.UsageError`; `DropShorterLongHelpFormatter` collapses duplicate long-option spellings in help.
- Configuration surface: `FILE_OR_DIR` positional gathers test targets; `addini()` registers ini schema including `paths`, `args`, `linelist`, `bool`.
- Dependencies/integration: used by `Config`; emits deprecation warnings from `_pytest.deprecated` for legacy `%default` and string `type=` forms; integrates with `_pytest._argcomplete`.
- Risks: `OptionGroup.addoption()` rejects lowercase short options for normal groups, reserving them for pytest core internals via `_addoption`; custom `_parse_optional()` backport for Python <3.9 changes argparse behavior and must remain aligned with CPython semantics.
- Study notes: `parse_args()` treats unknown non-dash tokens as extra `file_or_dir` targets, but unknown dash-prefixed tokens become hard usage errors with added contextual info.
