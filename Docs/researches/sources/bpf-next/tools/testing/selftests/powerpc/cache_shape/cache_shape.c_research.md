# Research: sources/bpf-next/tools/testing/selftests/powerpc/cache_shape/cache_shape.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/cache_shape/cache_shape.c`
Purpose: read auxv cache-shape entries and require either a complete set or none at all. Important pieces are the fallback `AT_L*_*` constants, `print_size()`, `print_geo()`, and the `found` accounting in `test_cache_shape()`. Integration depends on `utils.h` auxv helpers; study notes are that this is an ABI/introspection test rather than a performance test, and it treats partial auxv exposure as failure.
