# Research: sources/babeltrace/tests/lib/test-trace-ir-ref.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-trace-ir-ref.cpp`
- Purpose/key symbols: Two reference-management tests: a C++ Trace IR ownership scenario (`getRefCount()`, `createTc1()`, `testExampleScenario()`) and a legacy CTF writer smoke test. It uses internal `bt_object.ref_count` inspection via `common/object-struct.h`.
- Dependencies/integration: Couples public C++ trace IR wrappers with private object-layout knowledge for the first half, then uses the old `babeltrace2-ctf-writer` C API for end-to-end trace generation in the second half.
- Risks/study notes: The refcount scenario validates parent/child retention rules when users hold `TraceClass`, `StreamClass`, or `EventClass` references independently. It is valuable for studying lifetime propagation, but it relies on internal structs, so it is tightly coupled to implementation details.
