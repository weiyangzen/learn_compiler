# Research: sources/bpf-next/tools/testing/selftests/mm/mremap_dontunmap.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mremap_dontunmap.c`
- Purpose/integration: focused regression suite for `MREMAP_DONTUNMAP`, covering plain anonymous moves, shmem-backed moves, fixed-destination moves, and partial-range moves.
- Key points: `kernel_support_for_mremap_dontunmap()` probes ABI availability, `check_region_contains_byte()` validates moved vs emptied regions page-by-page, and the shmem case explicitly allows older kernels to reject the operation with `EINVAL`; dependencies are `mremap`, `memfd_create`, anonymous/shmem mmap semantics, and kselftest; risks/study notes: source-region verification assumes anonymous mappings become zero-backed after PTE migration, while shmem intentionally still exposes the moved data at the old virtual address.
