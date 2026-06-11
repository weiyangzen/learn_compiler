# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-format.c

Source group: `group-002195-3173680862d9`
Grouped report: `Docs/researches/groups/group-002195-3173680862d9_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-format.c`
- Purpose: small shared helpers for CAMSS format lookup and matching.
- Important symbols: `camss_format_get_bpp()` maps media-bus code to `mbus_bpp`; `camss_format_find_code()` either returns a requested code or enumerates by index; `camss_format_find_format()` prefers exact `(code, pixelformat)` matches, then falls back to code-only.
- Dependencies/integration: operates on `struct camss_format_info` from `camss-format.h`; intended for reuse across CAMSS blocks that need consistent format translation.
- Risks/study notes: all helpers silently fall back to the first format or code on failure paths after warning/`-EINVAL` decisions, so unsupported-format bugs can degrade into wrong defaults if callers do not validate aggressively.
