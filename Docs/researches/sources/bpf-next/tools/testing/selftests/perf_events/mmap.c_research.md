# Research: sources/bpf-next/tools/testing/selftests/perf_events/mmap.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/perf_events/mmap.c`
Purpose: validates that perf ring buffer and AUX mappings resist partial remap/unmap/overwrite operations. Important symbols: `FIXTURE(perf_mmap)`, variants `rb` and `aux`, dynamic event-source discovery via `read_event_type()`, and tests `remap`, `unmap`, `map`. Dependencies/integration: scans `/sys/bus/event_source/devices/*/type`, uses `perf_event_open`, `perf_event_mmap_page`, and carefully arranged fixed-address VM regions to probe mmap semantics. Risks/study notes: setup is opportunistic and may skip if no suitable mappable or AUX-capable event exists; the test is checking VMA integrity rules as much as perf itself.
