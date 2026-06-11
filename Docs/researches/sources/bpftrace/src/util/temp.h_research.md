# Research: sources/bpftrace/src/util/temp.h

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/temp.h`
Declares move-only `TempFile` and `TempDir` wrappers and file creation within temp dirs. Integration role is temporary artifact lifecycle management. Study note: `TempDir::create_file()` does not create intermediate directories despite allowing path components in `name`.
