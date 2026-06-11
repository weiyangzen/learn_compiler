# Research: sources/bpf-next/include/uapi/linux/trace_mmap.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/trace_mmap.h`
Describes the mmap-visible metadata page for kernel tracing ring buffers. `struct trace_buffer_meta` exposes buffer geometry, reader state, counters, and loss/overrun stats; `TRACE_MMAP_IOCTL_GET_READER` advances/swaps the reader. It depends on `<linux/types.h>` and integrates with tracing consumers that mmap ring buffers instead of reading via text interfaces. Risks are snapshot consistency and cross-version expectations around `meta_struct_len`/`flags`; study it as a binary metadata contract.
