# Research: sources/bpf-next/include/linux/zstd_errors.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/zstd_errors.h`
- Purpose: exposes stable-ish zstd error enums and string conversion for the kernel zstd wrapper.
- Important symbols: `ZSTD_ErrorCode` enum with named failures spanning format issues, parameter validation, memory/workspace sizing, buffer sizing, no-forward-progress, and several newer unstable codes above 100; `ZSTD_getErrorString()` maps enum to text.
- Visibility/configuration: `ZSTDERRORLIB_VISIBLE`, `ZSTDERRORLIB_HIDDEN`, and `ZSTDERRORLIB_API` handle symbol visibility, with GCC visibility attributes when available.
- Integration role: consumed by `linux/zstd.h`, which aliases `ZSTD_ErrorCode` to `zstd_error_code` and uses the error taxonomy in its helper API.
- Risks: the comments explicitly say only values below 100 are considered stable and older library versions may not pin values the same way. Code should prefer symbolic enums and `zstd_is_error()` over hard-coded integers.
- Study notes: this file is mostly ABI documentation. The strongest signal is that zstd error handling is intended to be symbolic and wrapper-driven, not numeric-comparison driven.
