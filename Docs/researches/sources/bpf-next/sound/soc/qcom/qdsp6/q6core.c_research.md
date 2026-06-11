# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6core.c

Source group: `group-004378-ba17b8ea4a73`
Grouped report: `Docs/researches/groups/group-004378-ba17b8ea4a73_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6core.c`
- Purpose: minimal AVCS/q6core service that checks ADSP readiness and caches DSP service/API version tables.
- Important symbols/config: global `g_core`, `q6core_callback()`, `q6core_get_fwk_versions()`, `q6core_get_svc_versions()`, `__q6core_is_adsp_ready()`, `q6core_get_svc_api_info()`, and `q6core_is_adsp_ready()`. Timeouts are `ADSP_STATE_READY_TIMEOUT_MS` and `Q6_READY_TIMEOUT_MS`.
- Dependencies: APR transport and DSP error codes from `q6dsp-errno.h`.
- Integration role: shared support service for other qdsp6 drivers, especially `q6afe.c` and `q6asm.c`, which query API versioning or gate behavior on ADSP readiness.
- Risks: `q6core_get_svc_api_info()` returns `0` when `!g_core` or `!ainfo`, which does not match its documented error behavior; callbacks `kmemdup()` entire version payloads and rely on one-time lazy fetch to avoid leaks; singleton `g_core` means multi-instance support is not modeled.
- Study notes: version discovery prefers the newer framework-version command and falls back to older service-version tables when unsupported.
