# Research: sources/bcc/tests/cc/test_shared_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_shared_table.cc`
- Purpose: verifies BCC “shared table” namespacing semantics across multiple `ebpf::BPF` instances.
- Important symbols/config: `BPF_TABLE_SHARED("array", ...)` vs `BPF_TABLE("extern", ...)`; constructors pass namespace strings `"ns1"` / `"ns2"` and disable rw engine.
- Dependencies: `BPF.h`, Catch2.
- Integration role: demonstrates that programs in the same logical namespace share a backing map, while different namespaces remain isolated.
- Risks/study notes: namespace concept is BCC-internal, not Linux namespaces; correctness depends on how the library keys shared-map registries.
