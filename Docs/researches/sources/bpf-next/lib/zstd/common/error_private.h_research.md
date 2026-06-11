# Research: sources/bpf-next/lib/zstd/common/error_private.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/error_private.h`
- Private zstd error framework: wraps exported error enums, detects error-valued `size_t`, exposes name lookup, and defines debug-friendly return/forward macros.
- Important symbols/macros are `ERR_isError()`, `ERR_getErrorCode()`, `ERR_getErrorName()`, `ERROR(name)`, `RETURN_ERROR_IF`, `RETURN_ERROR`, and `FORWARD_IF_ERROR`; dependencies include `<linux/zstd_errors.h>`, `compiler.h`, `debug.h`, and `zstd_deps.h`.
- Study note: this header is central to zstd’s error style; most callers return encoded negative `size_t` values, so understanding these macros is necessary before following control flow in the rest of the zstd code.
