# Research: sources/bpftrace/src/stdlib/include/linux/perf_event.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/perf_event.h`
- Purpose: very large UAPI definition for perf events: event kinds, sample/read formats, `perf_event_attr`, ioctl numbers, mmap page layout, record types, and branch/memory-source metadata.
- Important symbols: event type enums (`perf_type_id`, `perf_hw_id`, `perf_sw_ids`), sample-format enums (`PERF_SAMPLE_*`, branch sample bits), `struct perf_event_attr`, `struct perf_event_query_bpf`, `PERF_EVENT_IOC_*`, `struct perf_event_mmap_page`, misc flags (`PERF_RECORD_MISC_*`), `struct perf_event_header`, record enum (`PERF_RECORD_*`), `union perf_mem_data_src`, `struct perf_branch_entry`, `union perf_sample_weight`.
- Dependencies: `linux/types.h`, `linux/ioctl.h`, `asm/byteorder.h`; endianness-specific layouts depend on `__LITTLE_ENDIAN_BITFIELD`/`__BIG_ENDIAN_BITFIELD`.
- Integration role: core userspace/kernel ABI for `perf_event_open`, ring-buffer consumption, PMU configuration, BPF attachment via perf, and branch/memory analysis.
- Risks/study notes: this header is packed with versioned/extensible ABI; `perf_event_attr.size` gates forward compatibility, bitfields are endianness-sensitive, and many record payloads are conditional on `sample_type` bits.
