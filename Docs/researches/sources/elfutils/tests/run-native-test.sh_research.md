# Research: sources/elfutils/tests/run-native-test.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-native-test.sh`
Purpose: exercises backend/native unwinding/register support against the running host by attaching to real native processes.

Important symbols/configuration: builds a trivial looping program from generated `native.c`; `native_test()` runs each tool against itself (`-e`), the current shell (`-p $$`), and the spawned `native` process. Tested tools: `allregs`, `funcretval`.

Dependencies/integration: depends on a working host C compiler, process control (`kill`, `wait`, `trap`), and the two built tools. This is integration coverage for host backend completeness.

Risks/study notes: highly platform/environment dependent; comments explicitly say missing backend support should fail here. Cleanup logic is important because the test intentionally spawns a persistent process.
