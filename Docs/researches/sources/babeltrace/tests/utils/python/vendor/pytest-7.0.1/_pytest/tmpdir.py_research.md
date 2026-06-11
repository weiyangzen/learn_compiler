# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/tmpdir.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/tmpdir.py`
Purpose: session-scoped temporary directory factory and `tmp_path` fixtures using `pathlib.Path`.

Important symbols/config: `TempPathFactory` handles `--basetemp`, secure numbered directory creation, retention/cleanup, and user-specific temp roots. `pytest_configure` attaches `_tmp_path_factory` to `Config`; fixtures `tmp_path_factory` and `tmp_path` expose it; `_mk_tmp` sanitizes node names to 30 chars with non-word replacement.

Dependencies/integration: relies on `_pytest.pathlib` helpers (`make_numbered_dir`, `make_numbered_dir_with_cleanup`, `rm_rf`, `LOCK_TIMEOUT`), `MonkeyPatch` for config attachment, and fixture machinery. It is a core test resource provider used across pytest tests/plugins.

Risks/study notes: security-sensitive path handling is explicit: `_ensure_relative_to_basetemp` rejects escaping paths, Unix ownership/permission checks harden shared temp roots, and `--basetemp` forcibly removes any existing directory. The fallback username logic and Windows permission differences are worth noting.
