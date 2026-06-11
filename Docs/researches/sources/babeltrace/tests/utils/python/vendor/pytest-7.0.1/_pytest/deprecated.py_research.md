# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/deprecated.py

Source group: `group-000048-bd8dcb2637c8`
Grouped report: `Docs/researches/groups/group-000048-bd8dcb2637c8_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/deprecated.py`
Purpose: central catalog of deprecation warnings/messages and the internal-access guard helper.

- Important symbols: warning constants such as `STRICT_OPTION`, `YIELD_FIXTURE`, `ARGUMENT_TYPE_STR`, `HOOK_LEGACY_PATH_ARG`; `DEPRECATED_EXTERNAL_PLUGINS` blocks redundant external plugins; `check_ispytest()` warns on private/internal API misuse.
- Dependencies/integration: imported broadly across parser, config, fixtures, hook compat, and plugin registration paths; warning payloads use `_pytest.warning_types`.
- Risks: warning strings encode compatibility contracts; changing names or message formats can affect downstream tests/plugins that assert on warnings.
- Study notes: `check_ispytest()` is the recurring pattern for soft-protecting private constructors/functions without immediately breaking external callers.
