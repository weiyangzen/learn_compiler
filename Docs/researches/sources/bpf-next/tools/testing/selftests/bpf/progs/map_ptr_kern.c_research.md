# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_ptr_kern.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_ptr_kern.c`
Purpose: extensive CO-RE/preserve-access-index introspection of kernel-internal map structs through direct map symbol addresses. It mirrors many internal map layouts, validates metadata fields, does a few runtime checks (`count.counter`, inner-map lookup, ringbuf positions), and records failure context in `g_map_type`/`g_line`. Risks: highly ABI-sensitive by design; user space must set `page_size` for the ringbuf case.
