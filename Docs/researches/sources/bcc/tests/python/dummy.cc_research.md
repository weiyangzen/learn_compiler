# Research: sources/bcc/tests/python/dummy.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/dummy.cc`
- Purpose: simple long-lived process fixture for Python-side symbol/uprobe-style tests.
- Important symbols/config: `some_namespace::some_function` is `static` and `noinline`; `main()` prints its address and result, then sleeps.
- Dependencies: stdio, `sleep`.
- Integration role: supplies a predictable process with a known function symbol/address for external inspection.
- Risks/study notes: internal linkage plus name mangling may matter for symbol-resolution expectations; printed address is runtime-specific.
