# Research: sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_parser.py

Source group: `group-000061-954a712aecbd`
Grouped report: `Docs/researches/groups/group-000061-954a712aecbd_research.md`

## `sources/babeltrace/tests/utils/python/vendor/pytest-7.4.3/packaging/_parser.py`
- Purpose: handwritten recursive-descent parser for PEP 508 requirements and marker expressions.
- Important symbols: AST-ish nodes `Variable`, `Value`, `Op`; `ParsedRequirement`; parsing entry points `parse_requirement()` and `parse_marker()`; helpers for extras, specifiers, markers, env vars, and quoted strings.
- Dependencies: local `_tokenizer.DEFAULT_RULES` and `Tokenizer`, stdlib `ast`.
- Integration role: `requirements.Requirement` and `markers.Marker` both build their internal structures from this parser.
- Risks: parser correctness depends on tokenizer token boundaries and custom error spans; recursive marker representation uses `Any` due to typing limits, so shape is convention-based.
- Study notes: requirement parsing splits into `name/extras` then either `@ URL` or specifier+marker, which matches PEP 508 structure.
