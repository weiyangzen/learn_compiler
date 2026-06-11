# Research: sources/bpf-next/include/linux/buildid.h

Source group: `group-003747-57281c885a10`
Grouped report: `Docs/researches/groups/group-003747-57281c885a10_research.md`

## `sources/bpf-next/include/linux/buildid.h`
Purpose: interfaces for extracting ELF build IDs from VMAs, files, or raw buffers, plus a small buffered reader abstraction. Important symbols are `BUILD_ID_SIZE_MAX`, `build_id_parse*()` variants, CONFIG-gated `vmlinux_build_id` support, `struct freader`, and `freader_*()` helpers. Dependencies are generic kernel types plus file/folio/VMA structures; integration role is perf, crash dump, and symbol-identification plumbing. Risk/study note: `struct freader` is a tagged union by convention only, so callers must initialize it through the matching helper.
