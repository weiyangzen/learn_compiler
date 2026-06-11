# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_parser.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_parser.c`
- Purpose: parses capability/property blobs returned by firmware into `venus_core->caps`, codec masks, format tables, profile/level tables, and max-session limits.
- Important symbols: `init_codecs()`, `for_each_codec()`, `parse_codecs()`, `parse_caps()`, `parse_profile_level()`, `parse_raw_formats()`, `hfi_platform_parser()`, and exported `hfi_parser()`.
- Dependencies: uses `core.h`, `hfi_helper.h`, `hfi_parser.h`, platform callbacks from `hfi_platform_get()`/`hfi_platform_get_codecs()`, and many HFI property structs/constants from other headers.
- Integration role: bridges raw firmware property frames to the driver’s normalized capability model; for v1xx it accumulates per-session capability discovery and marks matching `hfi_plat_caps.valid` in `parser_fini()`, while later versions can fall back to static platform capability tables.
- Risks and study notes: size accounting is subtle and inconsistent across property types (`parse_caps()` returns `sizeof(*caps)` despite variable-length payload, `parse_alloc_mode()` returns only `sizeof(*mode)`), so malformed or version-skewed firmware blobs could desynchronize the parser; bounds checks exist but several paths rely on implicit struct packing and word alignment.
