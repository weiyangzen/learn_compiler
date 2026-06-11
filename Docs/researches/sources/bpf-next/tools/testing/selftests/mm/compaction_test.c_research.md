# Research: sources/bpf-next/tools/testing/selftests/mm/compaction_test.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/compaction_test.c`
Purpose: regression test for compaction of unevictable pages by fragmenting memory with many `MAP_LOCKED` mappings, then requesting hugepages and checking how much can be allocated.

Important symbols/configuration: `MAP_SIZE_MB=100`; `prereq()` checks `/proc/sys/vm/compact_unevictable_allowed`; `set_zero_hugepages()`, `check_compaction()`, `read_memory_info()` via shell commands.

Dependencies: root, `/proc/sys/vm/nr_hugepages`, `/proc/meminfo`, `RLIMIT_MEMLOCK`, kselftest.

Integration role: coarse end-to-end effectiveness test for compaction behavior visible via hugepage allocation success.

Risks: environment-invasive and memory-heavy; cleanup/restoration relies on writing old hugepage count back; linked-list cleanup loop looks buggy because it advances `entry` twice and leaks nodes.

Study notes: pass criterion is `compaction_index <= 3`, meaning at least about one-third of 80% free memory becomes hugepages after fragmentation.
