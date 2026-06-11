# Research: sources/bpf-next/tools/testing/selftests/drivers/dma-buf/udmabuf.c

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/dma-buf/udmabuf.c`
Purpose: exercise `/dev/udmabuf` creation ABI, error validation, and page migration semantics for normal and hugepage-backed memfds. Important symbols are `create_memfd_with_seals()`, `create_udmabuf_list()`, `compare_chunks()`, and the seven main checks for alignment/size rejection, non-memfd rejection, basic creation, 4K migration, hugepage migration, and pin-before-write behavior. Risk/study note: `compare_chunks()` owns and unmaps both mappings internally, which is easy to misuse, and the hugepage cases assume `MFD_HUGETLB` support on the host.
