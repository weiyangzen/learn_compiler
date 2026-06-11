# Research: sources/bpftrace/src/util/temp.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/temp.cpp`
Implements RAII temp-file/temp-dir creation and cleanup, with shared mutable-pattern handling for `mkostemp`/`mkdtemp`, full writes, and recursive directory deletion on destruction. Depends on `SystemError` and filesystem APIs. Integration role: scratch files/dirs for toolchain interop and tests. Risks: destructor cleanup is best-effort only, and fixed-name temp files use `O_EXCL` but not `O_CLOEXEC`.
