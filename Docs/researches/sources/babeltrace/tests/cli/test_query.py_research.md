# Research: sources/babeltrace/tests/cli/test_query.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_query.py`
- Purpose: exercises `babeltrace2 query` success paths, parameter merge ordering, and several failure modes.
- Key symbols/config: module fixture `plugin_dir`; success cases show ordered `-p` overriding; failure cases cover query-method exception, missing component class, and malformed parameter syntax.
- Dependencies/integration/risks: depends on the local query plugin plus CLI utils. It asserts that failures produce empty stdout, non-zero exit, generic `ERROR:` framing, and a specific diagnostic substring.
