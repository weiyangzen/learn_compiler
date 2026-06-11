# Research: sources/bpf-next/lib/zstd/common/error_private.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/error_private.c`
- Centralized mapping from internal zstd error enums to human-readable strings.
- Main symbol is `ERR_getErrorString()`; it depends on `error_private.h` and optionally strips strings with `ZSTD_STRIP_ERROR_STRINGS`.
- Integration note: this is the only string table for many error paths, so it matters for binary size and for debugability of all higher-level modules.
