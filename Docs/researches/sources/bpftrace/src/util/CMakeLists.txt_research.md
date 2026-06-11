# Research: sources/bpftrace/src/util/CMakeLists.txt

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/CMakeLists.txt`
Build definition for the `util` static library. It enumerates utility sources, publishes `KERNEL_HEADERS_DIR` as a compile definition, and links `debugfs`, `libelf`, and zlib. Integration role: this is the build aggregation point for low-level helpers reused across `libbpftrace`. Risk is mostly build/config related: any source omitted here silently disappears from the library, and `KERNEL_HEADERS_DIR` becomes part of the ABI/config surface.
