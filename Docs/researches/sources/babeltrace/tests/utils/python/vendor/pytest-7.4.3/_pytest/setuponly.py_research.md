# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/setuponly.py

Source group: `group-000060-30952c636f68`
Grouped report: `Docs/researches/groups/group-000060-30952c636f68_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/setuponly.py`
- Purpose: implements `--setuponly` and `--setupshow` debugging behavior.
- Important symbols/configuration: CLI options `--setuponly`/`--setup-only`, `--setupshow`/`--setup-show`; hooks `pytest_fixture_setup`, `pytest_fixture_post_finalizer`, `pytest_cmdline_main`; helper `_show_fixture_action()`.
- Dependencies: `FixtureDef`, `SubRequest`, `Scope`, terminal writer, capture manager, `_pytest._io.saferepr`.
- Integration role: displays fixture setup/teardown tree and fixture parameter values, and makes `--setuponly` imply `setupshow`.
- Risks: output path suspends global capture manually; if third-party capture plugins behave differently, display ordering may vary.
- Study notes: indentation derives from reversed `Scope` order, giving broader scopes less indentation; parametrized fixtures stash `cached_param` dynamically on `FixtureDef`.
