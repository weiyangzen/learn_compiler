# Research: sources/babeltrace/tests/cli/test_params.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_params.py`
- Purpose: end-to-end validation of CLI parameter-string parsing across scalar, collection, and nested map syntaxes.
- Key symbols/config: parametrized cases cover nulls, booleans, signed/unsigned integers with different bases, strings with escapes, floats, scientific notation, arrays, and maps; runs `sink.params.SinkThatPrintsParams`.
- Dependencies/integration/risks: depends on local params plugin and CLI utils. Because output is normalized via helper formatting, this file is a compact spec for parameter parser semantics and merge behavior.
