# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/assertion/rewrite.py

Source group: `group-000047-42aa2ec539a4`
Grouped report: `Docs/researches/groups/group-000047-42aa2ec539a4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/_pytest/assertion/rewrite.py`
- Purpose: pytest’s AST assertion rewriter and import hook, including rewritten-pyc cache management.
- Important symbols: `assertstate_key`, `PYTEST_TAG`/`PYC_TAIL`, `AssertionRewritingHook`, `_rewrite_test`, `_read_pyc`, `_write_pyc_fp`/`_write_pyc`, `rewrite_asserts()`, `_get_assertion_exprs()`, `AssertionRewriter`, `try_makedirs()`, `get_cache_dir()`.
- Dependencies/integration: built on `ast`, `importlib`, `marshal`, `tokenize`, vendored assertion `util`, pytest `Config`/`Session`, and path helpers; inserted into `sys.meta_path` by `install_importhook()` to rewrite test modules, `conftest.py`, and explicitly marked packages.
- Risks/study notes: rewriting is deliberately skipped for namespace packages, non-source loaders, unreadable files, and docstrings containing `PYTEST_DONT_REWRITE`; pyc writes are best-effort and intentionally ignore many filesystem failures; generated temp names use invalid identifier characters like `@py_assert...` to avoid source collisions inside AST-generated code.
