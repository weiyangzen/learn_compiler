# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/helpers.py

Source group: `group-000055-6a27cfb067e7`
Grouped report: `Docs/researches/groups/group-000055-6a27cfb067e7_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.0.1/pyparsing/helpers.py`
- Purpose: convenience constructors and canned parser fragments for common grammar patterns such as counted arrays, repeated previous tokens, delimited/nested structures, HTML/XML tags, expression grammars, comments, and deprecated compatibility wrappers.
- Important symbols: `counted_array`, `match_previous_literal`, `match_previous_expr`, `one_of`, `dict_of`, `original_text_for`, `nested_expr`, `_makeTags`, `make_html_tags`, `make_xml_tags`, `infix_notation`, and deprecated `indentedBlock`.
- Dependencies: imports almost all parser primitives from `.core`, utility helpers from `.util`, and standard `html.entities`, `re`, `typing`; runtime behavior depends on parse actions mutating `Forward` expressions and `ParseResults`.
- Integration role: this is the “ergonomics layer” over core pyparsing primitives, shaping many public high-level APIs and backward-compatible aliases used by third-party grammars.
- Risks/study notes: several helpers explicitly warn they are incompatible with packrat parsing because they mutate parser state during parse actions (`match_previous_*`, `indentedBlock`); `one_of()` prefers regex generation for speed but falls back to `MatchFirst` on regex errors; `nested_expr()` and `_makeTags()` are careful about ignored content and namespace immutability, but both are stateful enough that parse-action ordering matters.
