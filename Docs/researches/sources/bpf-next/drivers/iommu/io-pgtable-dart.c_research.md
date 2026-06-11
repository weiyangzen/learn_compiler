# Research: sources/bpf-next/drivers/iommu/io-pgtable-dart.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/io-pgtable-dart.c`
Purpose: Apple DART/DART2 io-pgtable allocator and mapper.

Important symbols/configuration: `struct dart_io_pgtable`, DART1/DART2 address/protection encodings, table walk helpers `dart_get_index()/dart_get_last()`, map/unmap/translate ops, and allocator `apple_dart_alloc_pgtable()` with exported `io_pgtable_apple_dart_init_fns`.

Dependencies/integration/risks/study notes: Relies on coherent walks, fixed single-granule page sizes, and Apple-specific TTBR/level metadata in `cfg->apple_dart_cfg`. The format split mainly affects address packing and permission bits. Risks are sparse-table lifetime management and limited validation of mixed DART1/DART2 assumptions outside the declared OAS/page-size bounds.
