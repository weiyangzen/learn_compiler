# Research: sources/binutils-gdb/gdb/python/py-record.h

Source group: `group-000343-dfa7057d092c`
Grouped report: `Docs/researches/groups/group-000343-dfa7057d092c_research.md`

## `sources/binutils-gdb/gdb/python/py-record.h`
- Purpose: shared definitions for Python record wrapper objects and constructors.
- Important symbols: `recpy_record_object` holds `thread_info*` plus `record_method`; `recpy_element_object` holds `thread_info*`, `record_method`, and numeric element id; extern type objects for instruction/function/auxiliary wrappers; constructors for instruction/function/gap/auxiliary objects.
- Dependencies: `inferior.h`, `python-internal.h`, `record.h`.
- Integration role: common ABI between generic record code and method-specific backends.
- Risks: wrappers directly embed raw thread pointers; validity relies on backend accessors re-checking live trace state.
- Study notes: `recpy_gap_new` is the only constructor that does not reference a thread or record method.
