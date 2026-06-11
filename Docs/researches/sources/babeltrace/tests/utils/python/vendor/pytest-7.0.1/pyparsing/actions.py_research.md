# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/actions.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/actions.py`
Purpose: helper parse actions for vendored `pyparsing`, including one-shot actions, quote stripping, column validation, attribute filtering, and replacement transforms.

Important symbols/configuration: `OnlyOnce`, `match_only_at_col`, `replace_with`, `remove_quotes`, `with_attribute`, `with_class`, and compatibility aliases like `replaceWith`. `with_attribute.ANY_VALUE` is a sentinel for presence-only checks.

Dependencies/integration: depends on `ParseException`, `col`, and PEP8 compatibility helper `replaced_by_pep8`; intended to be attached to parser elements via `set_parse_action`.

Risks/study notes: parse actions raise `ParseException` directly to reject matches; `OnlyOnce` requires explicit `reset()` for reuse; HTML/XML attribute helpers assume token names already exist in parsed tag results.
