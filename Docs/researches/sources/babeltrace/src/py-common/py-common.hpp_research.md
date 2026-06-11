# Research: sources/babeltrace/src/py-common/py-common.hpp

Source group: `group-000037-eaba1b44bad7`
Grouped report: `Docs/researches/groups/group-000037-eaba1b44bad7_research.md`

## `sources/babeltrace/src/py-common/py-common.hpp`
- Purpose: C++ header exposing Python string-list to `std::vector<const char *>` conversion.
- Important symbols/config: `btPyStrListToVector(PyObject *py_str_list)`.
- Dependencies: `Python.h`, `<vector>`.
- Integration role: lightweight C++-side convenience API parallel to the C helpers.
- Risks: header comment says “resulting array must be freed by caller”, but the function actually returns a value-owning `std::vector`; only the pointed-to strings are borrowed. The comment is stale/misleading.
- Study notes: review any callers for object-lifetime assumptions around borrowed UTF-8 pointers.
