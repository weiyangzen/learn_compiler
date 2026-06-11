# Research: sources/bpf-next/tools/perf/tests/fdarray.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/fdarray.c`
- Purpose: tests `api/fd/array` filtering and auto-growth behavior for pollfd-style descriptor arrays.
- Key symbols: `fdarray__init_revents()` seeds synthetic descriptors; `test__fdarray__filter()` checks filtering semantics against `POLLHUP`; `test__fdarray__add()` uses local macros `FDA_ADD`/`FDA_CHECK` to verify insertion order, `nr` growth, and retained contents after realloc.
- Dependencies/integration: directly exercises `fdarray__new`, `fdarray__filter`, `fdarray__add`, `fdarray__fprintf`, and debug verbosity output.
- Risks/study notes: this is structural/unit coverage only; it does not exercise callback-based filtering, error paths from realloc under pressure, or real OS poll interactions.
