# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/exceptions.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/exceptions.py`
Purpose: attrs-specific exception taxonomy.

Important symbols/config: immutable/frozen errors (`FrozenError`, `FrozenInstanceError`, `FrozenAttributeError`), structural misuse errors (`NotAnAttrsClassError`, `AttrsAttributeNotFoundError`, `UnannotatedAttributeError`, `DefaultAlreadySetError`, `PythonTooOldError`), and `NotCallableError`.

Dependencies/integration: raised across `_make`, `_funcs`, and `setters`. `FrozenError` mirrors `namedtuple`’s `AttributeError`-style semantics.

Risks/study notes: `NotCallableError.__init__` uses `super(TypeError, self).__init__(...)`, which is unusual and worth scrutiny; it still stores `msg`/`value` manually and overrides `__str__`.
