# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/deprecated.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/deprecated.py`
Central registry for deprecation warnings/messages and the internal privacy guard `check_ispytest`. Important symbols are warning constants like `DEPRECATED_EXTERNAL_PLUGINS`, `STRICT_OPTION`, `HOOK_LEGACY_PATH_ARG`, `HOOK_LEGACY_MARKING`, and argument-related warnings, mostly built from `PytestDeprecationWarning`, `PytestRemovedIn8Warning`, and `UnformattedWarning`. Dependencies are limited to warning-type classes and `warn`. Integration role is cross-cutting: many subsystems import these constants to standardize messaging and future-removal tracking. Risk is mostly maintenance drift if call sites stop matching documented migrations; study notes: this file is best read as policy data referenced elsewhere, not as behavior on its own.
