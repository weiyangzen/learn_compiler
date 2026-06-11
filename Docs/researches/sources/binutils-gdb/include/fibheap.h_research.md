# Research: sources/binutils-gdb/include/fibheap.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/fibheap.h`
Purpose: public API and layout for a Fibonacci heap container. Important symbols: opaque-ish pointer typedefs `fibheap_t`/`fibnode_t`, node fields for circular doubly linked root/child lists, `key`/`data`, and packed `degree`/`mark` bitfields; API supports creation, insert, min access, key/data replacement, extract-min, delete-node, union, and teardown. Dependency is `ansidecl.h` for C/C++ portability; it also relies on `size_t`. Integration role: reusable utility structure for algorithms needing fast meld/decrease-key. Risks/study notes: structs are not truly opaque, so ABI depends on field layout and bitfield width; `fibheapkey_t` is only `long`, which may be narrow or signed in ways callers must respect.
