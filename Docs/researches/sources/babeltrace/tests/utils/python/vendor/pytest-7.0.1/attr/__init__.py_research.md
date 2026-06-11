# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/__init__.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/__init__.py`
Purpose: public runtime entrypoint for vendored `attrs`, re-exporting classic and next-gen APIs, metadata, aliases, and version info.

Important symbols/config: exports `attrs/attrib`, `define/field/frozen/mutable`, helpers like `asdict/evolve/fields`, config toggles, and comparison builders. Aliases `s`, `ib`, `attr`, `attributes`, and `dataclass = partial(attrs, auto_attribs=True)` preserve legacy ergonomics.

Dependencies/integration: pulls together internals from `_make`, `_next_gen`, `_funcs`, `_cmp`, and `_version_info`. Pytest internals use `attr.s` and `attr.ib` directly, so this vendored package is part of pytest’s implementation surface inside the repository subset.

Risks/study notes: Python 3.6 deprecation warning is emitted at import time on old interpreters. `__all__` defines the supported public surface; matching this against `.pyi` is important for typing/runtime consistency.
