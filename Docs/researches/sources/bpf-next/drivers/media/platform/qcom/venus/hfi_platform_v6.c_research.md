# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform_v6.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_platform_v6.c`
- Purpose: supplies static v6 platform capabilities, codec frequency data, and the v6 buffer-requirement hook.
- Important symbols: `caps[]`, `get_capabilities()`, `get_codecs()`, `codec_freq_data[]`, `get_codec_freq_data()`, and exported `hfi_plat_v6` with `.bufreq = hfi_plat_bufreq_v6`.
- Dependencies: same general HFI/V4L2/core dependencies as v4, plus the v6 buffer backend.
- Integration role: platform description for 6xx-class hardware, including higher 8K-oriented caps and per-codec clock coefficients.
- Risks and study notes: lite v6 returns `NULL` capabilities and early-outs codec queries, so callers must handle missing platform caps gracefully; hardcoded `*count = 8` in `get_codecs()` assumes the table shape rather than deriving it.
