# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_next_gen.py

Source group: `group-000051-a41ab745945b`
Grouped report: `Docs/researches/groups/group-000051-a41ab745945b_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/attr/_next_gen.py`
Purpose: “modern” attrs API layer (`define`, `field`, `mutable`, `frozen`) with different defaults than classic `attr.s/attr.ib`.

Important symbols/config: `define` defaults to `slots=True`, `auto_exc=True`, `auto_detect=True`, `order=False`, and mutable-class `on_setattr` convert+validate behavior. It auto-detects `auto_attribs` by first trying annotated mode and falling back on `UnannotatedAttributeError`. `field`, `asdict`, and `astuple` are streamlined wrappers.

Dependencies/integration: built directly atop `_make.attrs/attrib`, `_funcs`, and `setters`; `frozen` is a `partial(define, frozen=True, on_setattr=None)` alias. Publicly re-exported from `attr.__init__`.

Risks/study notes: inherited frozen-ness disables `on_setattr`, and explicitly requesting hooks on a subclass of a frozen base raises. The auto-attribs fallback behavior is convenient but means class shape can depend on whether annotations are complete.
