# Research: sources/bpf-next/tools/testing/selftests/mm/madv_populate.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/madv_populate.c`
- Purpose/integration: validates `MADV_POPULATE_READ` and `MADV_POPULATE_WRITE` on anonymous private memory, including protection constraints, holes, actual population, and soft-dirty side effects.
- Key points: `sense_support()` gates the ABI, `range_is_populated()` / `range_is_softdirty()` inspect `/proc/self/pagemap` through `vm_util.h`, and the main path conditionally adds soft-dirty cases if `softdirty_supported()`; dependencies are `linux/mman.h`, `kselftest.h`, pagemap visibility, and vm helpers; risks/study notes: comment text in `test_softdirty()` says READ “should set softdirty” but the assertion expects the opposite, so the code is the authoritative behavior here.
