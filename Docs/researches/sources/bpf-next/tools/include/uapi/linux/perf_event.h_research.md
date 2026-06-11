# Research: sources/bpf-next/tools/include/uapi/linux/perf_event.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/perf_event.h`
- Purpose: primary perf UAPI header; defines event types, sampling formats, record layouts, mmap page ABI, ioctl commands, and `perf_event_attr`.
- Important symbols: `enum perf_type_id`, `perf_hw_id`, `perf_sw_ids`, `perf_event_sample_format`, branch sampling enums, `PERF_ATTR_SIZE_VER*`, `struct perf_event_attr`, `struct perf_event_mmap_page`, `enum perf_event_type`, `union perf_mem_data_src`, `struct perf_branch_entry`.
- Dependencies: `<linux/types.h>`, `<linux/ioctl.h>`, `<asm/byteorder.h>`; endian guards shape packed unions/bitfields.
- Integration role: contract between kernel perf subsystem and tools/perf, BPF/perf integrations, profilers, tracers, and record parsers.
- Risks: heavy ABI surface with versioned struct growth; bitfields and endianness-sensitive unions require exact compiler/view assumptions; `PERF_SAMPLE_RAW` is explicitly non-stable payload content.
- Study notes: `sample_id_all` appends identity fields to many record types for backward-compatible parsing; `perf_event_mmap_page` includes lockless userspace read protocol comments that are effectively part of the ABI.
