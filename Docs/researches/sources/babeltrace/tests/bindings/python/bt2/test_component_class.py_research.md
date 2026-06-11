# Research: sources/babeltrace/tests/bindings/python/bt2/test_component_class.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_component_class.py`
- Purpose: validates Python user component class definition rules, class metadata extraction, query behavior, and const component-class wrappers.
- Important symbols: `TestClassDef`, `TestUser`, `TestUserQuery`, and `TestConst`.
- Coverage: incomplete-class detection (`_IncompleteUserClass`), default/custom class names, docstring-derived `description` and `help`, class `addr`/equality, `_user_query` behavior including logging level propagation and return-type validation, and `QueryExecutor` against both Python classes and const component-class handles.
- Dependencies: `bt2`, `pytest`, `bt2.QueryExecutor`.
- Integration role: this file checks metaclass-like class registration behavior and the query interface that lets component classes answer discovery/configuration requests.
- Risks/study notes: docstring parsing expectations are exact enough that formatting changes matter; several tests distinguish between user Python classes and const component-class objects, which is a key conceptual split in the binding API.
