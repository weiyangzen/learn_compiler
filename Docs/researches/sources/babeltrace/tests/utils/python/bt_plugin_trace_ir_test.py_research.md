# Research: sources/babeltrace/tests/utils/python/bt_plugin_trace_ir_test.py

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/python/bt_plugin_trace_ir_test.py`
Defines a Python `bt2` source plugin named `trace-ir-test` that generates an event containing a wide cross-section of field classes and MIP-dependent features. Key symbols are helper `c()`, `AllFieldsIter`, and component class `AllFields`; dependencies are private/semi-private `bt2` field/component classes, `math`, and MIP/versioned field-location APIs. Integration role is schema/IR coverage testing; main risk is tight coupling to `bt2` internals (`_Field`, `_UserSourceComponent`, concrete private field classes) and duplicated MIP-0 vs MIP>0 construction branches.
