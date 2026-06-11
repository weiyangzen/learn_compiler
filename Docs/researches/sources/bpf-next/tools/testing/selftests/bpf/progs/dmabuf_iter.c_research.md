# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/dmabuf_iter.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/dmabuf_iter.c`
Purpose: iterator and `bpf_for_each()` coverage for DMA-BUF enumeration. Important symbols are hash map `testbuf_hash`, helper `sanitize_string()`, iterator program `dmabuf_collector()`, and syscall program `iter_dmabuf_for_each()`; dependencies are CO-RE reads from `struct dma_buf`, `BPF_SEQ_PRINTF`, and `bpf_for_each(dmabuf, ...)`, and risks are string sanitation assumptions, fixed name length, and reliance on optional buffer names.
