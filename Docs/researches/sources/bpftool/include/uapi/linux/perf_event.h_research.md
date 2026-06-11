# Research: sources/bpftool/include/uapi/linux/perf_event.h

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/include/uapi/linux/perf_event.h`
- Purpose: UAPI for perf events, sampling formats, record types, mmap ring buffer layout, and perf/BPF integration hooks.
- Important symbols/config: `enum perf_type_id`, `perf_event_sample_format`, `perf_branch_sample_type`, `struct perf_event_attr`, `PERF_ATTR_SIZE_VER*`, `PERF_EVENT_IOC_*`, `struct perf_event_mmap_page`, `enum perf_event_type`, `PERF_RECORD_BPF_EVENT`, `union perf_mem_data_src`, `struct perf_branch_entry`.
- Dependencies: includes `<linux/types.h>`, `<linux/ioctl.h>`, `<asm/byteorder.h>`; endian-dependent unions are gated on `__LITTLE_ENDIAN_BITFIELD` / `__BIG_ENDIAN_BITFIELD`.
- Integration role: provides ABI for perf-based BPF event reporting and profiling. bpftool may rely on these definitions when inspecting BPF/perf interactions or consuming kernel-exported structures.
- Risks: very dense forward/backward-compatible ABI. `struct perf_event_attr` size-versioning and packed bitfields are especially fragile. Endianness guards are mandatory for memory-source and weight unions.
- Study notes: the visible BPF-relevant pieces are `PERF_COUNT_SW_BPF_OUTPUT`, `PERF_RECORD_BPF_EVENT`, and `PERF_EVENT_IOC_QUERY_BPF`, but the file also defines the full surrounding perf record ecosystem.
