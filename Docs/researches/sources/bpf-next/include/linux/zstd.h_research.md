# Research: sources/bpf-next/include/linux/zstd.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/zstd.h`
- Purpose: kernel wrapper API around upstream zstd, exposing only the subset of compression/decompression features the kernel currently needs.
- Important symbols: helper functions (`zstd_compress_bound`, `zstd_is_error`, `zstd_get_error_code`, `zstd_get_error_name`, compression-level queries); typedef re-exports for upstream types such as `zstd_custom_mem`, `zstd_parameters`, `zstd_cctx`, `zstd_dctx`, `zstd_cdict`, `zstd_ddict`, `zstd_cstream`, `zstd_dstream`, `zstd_in_buffer`, `zstd_out_buffer`, `zstd_frame_header`, and `zstd_sequence`.
- Single-pass APIs: workspace-bound queries plus `zstd_init_cctx()`/`zstd_compress_cctx()` for compression and `zstd_init_dctx()`/`zstd_decompress_dctx()` for decompression. Advanced allocation-based context/dictionary constructors are also exported.
- Streaming APIs: workspace-bound queries and init/reset/compress/flush/end for compression; init/reset/decompress for decompression. The API heavily emphasizes caller-managed workspace sizing rather than internal allocation.
- Dictionary and frame inspection support: by-reference CDict/DDict creation, `zstd_find_frame_compressed_size()`, `zstd_get_frame_header()`, and optional block-level external sequence producer integration.
- Dependencies/integration: built on `linux/zstd_errors.h` and `linux/zstd_lib.h`; the wrapper exists because upstream symbols are not directly exported to kernel users.
- Risks: many APIs return `size_t` that may encode errors, so callers must consistently use `zstd_is_error()`. Several by-reference dictionary constructors require the underlying dictionary buffer to outlive the dict object. Workspace-bound functions are lower bounds, so mismatched parameter/workspace combinations will fail at init or runtime.
- Study notes: there are two usage styles here: emplaced-workspace contexts and allocator-backed advanced contexts. When auditing callers, verify which lifetime model they use and whether they honor the specific bound function matching their feature set (especially ext-sequence-producer variants).
