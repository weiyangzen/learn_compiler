# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_xmlgen.py

Source group: `group-000053-75170ac6bbb1`
Grouped report: `Docs/researches/groups/group-000053-75170ac6bbb1_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/py/_xmlgen.py`
Purpose: small XML/HTML generation and serialization library using Python objects as tag trees.

Important symbols/configuration: `NamespaceMetaclass`, `Tag`, `Namespace`, `HtmlTag`, `html`, `raw`, `SimpleUnicodeVisitor`, `HtmlVisitor`, and `escape`. HTML namespace whitelists allowed tag names and supports inline style via `html.Style`.

Dependencies/integration: pure-Python serializer; no external parser dependency. The generated objects serialize via `unicode()`/`str()` and visitor dispatch.

Risks/study notes: recursion detection is by object id; serialization rules differ between generic XML and HTML visitors; attribute ordering comes from `dir(tag.attr)`, so output order is not semantically curated; Python 2 compatibility helpers (`u`, custom `unicode`) remain embedded.
