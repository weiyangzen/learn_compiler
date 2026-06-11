# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_functools.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/importlib_metadata/_functools.py`
- Purpose: small decorator utilities copied from `jaraco.functools`.
- Important symbols: `method_cache()` creates per-instance cached bound methods; `pass_none()` short-circuits wrapped calls when first arg is `None`.
- Dependencies: stdlib `types/functools`.
- Integration role: used throughout discovery/parsing to avoid repeated work (`FastPath.lookup`, `FoldedCase.lower`) and simplify optional pipelines (`files()`, requirement parsing).
- Risks: `method_cache()` rewrites the instance attribute on first call, so later monkey-patching/wrapping the same method can surprise callers.
- Study notes: `pass_none()` is central to the code’s “nullable pipeline” style.
