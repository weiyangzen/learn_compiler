# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/warning_types.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/warning_types.py`
Purpose: central warning category definitions used across pytest internals plus a tiny runtime-formatting helper.

Important symbols/config: hierarchy rooted at `PytestWarning`; specific categories include config/collection/deprecation/experimental/unraisable/thread warnings. `PytestExperimentalApiWarning.simple()` builds a standard message. `UnformattedWarning` stores `(category, template)` and formats later.

Dependencies/integration: imported by warning emitters and exposed through the public `pytest` namespace via `__module__ = "pytest"`. Uses `attr.s` for `UnformattedWarning`, so vendored pytest depends on vendored attrs here.

Risks/study notes: versioned deprecation categories (`PytestRemovedIn7Warning`, `PytestRemovedIn8Warning`) are policy knobs used by `_pytest.warnings` filters. The `__module__` rewriting matters for public API identity and user-facing warning display.
