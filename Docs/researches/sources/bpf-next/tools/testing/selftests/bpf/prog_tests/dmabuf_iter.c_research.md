# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dmabuf_iter.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/dmabuf_iter.c`
- Purpose: validates a DMA-BUF iterator program over both `udmabuf` and system DMA-heap allocations. It creates named test buffers, inserts names into a hash map, attaches the iterator skeleton, and checks stream semantics, full enumeration, large-volume output, and open-coded iteration via a direct program run.
- Dependencies/integration: uses `dmabuf_iter.skel.h`, `/dev/udmabuf`, `/dev/dma_heap/system`, DMA-BUF naming ioctls, and iterator FDs created from BPF links. Risks/study notes: strongly dependent on kernel/device availability; `FIELD_COUNT`-based parsing assumes iterator text format stays stable.
