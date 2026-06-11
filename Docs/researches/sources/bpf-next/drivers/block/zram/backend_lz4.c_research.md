# Research: sources/bpf-next/drivers/block/zram/backend_lz4.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_lz4.c`
Purpose: zcomp backend for LZ4, with optional dictionary support. Important symbols: `struct lz4_ctx` with either raw workspace (`mem`) or stream objects (`dstrm`, `cstrm`), `lz4_setup_params()` which loads a dictionary stream into `params->drv_data`, and `lz4_compress()/decompress()` choosing plain vs “continue” APIs based on dictionary presence. Dependencies/integration: depends on kernel LZ4 APIs and the generic `zcomp_params` fields `level`, `dict`, `dict_sz`, `drv_data`.

Risks/study notes: parameter release must free the dictionary stream cached in `drv_data`; context creation mirrors that by allocating different state for dict and non-dict modes. Compression copies the prepared dictionary stream into `cstrm` before each request, so shared params stay immutable while per-context state is mutable. The file lacks an SPDX line in the visible snippet, unlike neighboring backends.
