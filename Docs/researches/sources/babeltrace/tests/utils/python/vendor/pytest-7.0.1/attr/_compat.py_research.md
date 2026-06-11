# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_compat.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_compat.py`
Purpose: interpreter-compatibility utilities for attrs internals.

Important symbols/config: runtime flags `PYPY`, `PY310`, `PY_3_12_PLUS`; `_AnnotationExtractor` introspects callable parameter/return annotations safely; `make_set_closure_cell` builds the closure-rewriting primitive used when cloning slotted classes; `repr_context` is a thread-local recursion guard for generated `__repr__`.

Dependencies/integration: `_make.py` relies on `set_closure_cell`, `_AnnotationExtractor`, and `repr_context`. It also depends on low-level code object behavior and diverges for PyPy and pre-3.8 CPython.

Risks/study notes: closure-cell rewriting is delicate and interpreter-version dependent; failure degrades to `just_warn`, meaning some generated slotted class methods using bare `super()`/`__class__` may misbehave. This is one of the most runtime-sensitive attrs internals.
