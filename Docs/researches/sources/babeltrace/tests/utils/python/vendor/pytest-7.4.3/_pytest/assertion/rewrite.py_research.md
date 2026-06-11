# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/assertion/rewrite.py

Source group: `group-000057-7e81079a0fa6`
Grouped report: `Docs/researches/groups/group-000057-7e81079a0fa6_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/_pytest/assertion/rewrite.py`
Implements pytest’s assertion-rewriting import hook and AST transformer. Core pieces are `AssertionRewritingHook` (PEP 302/451 finder/loader), `_rewrite_test`/`rewrite_asserts`, pyc cache helpers (`PYTEST_TAG`, `_read_pyc`, `_write_pyc`, `get_cache_dir`), and `AssertionRewriter`, which replaces `assert` nodes with value-capturing control flow and optional `pytest_assertion_pass` hook calls. It depends on `importlib`, `ast`, tokenization, `_pytest.assertion.util`, config/session state, and version-gated AST node aliases; integration is through config-installed import rewriting for test modules/plugins. Main risks are complex AST mutation/state tracking (`variables_overwrite`, scope stack, walrus handling), pyc race/compatibility edge cases, and Python-version-sensitive behavior. Study notes: trace `find_spec -> exec_module -> _rewrite_test -> AssertionRewriter.run -> visit_Assert`, then inspect helper formatting functions and `_get_assertion_exprs` for message reconstruction.
