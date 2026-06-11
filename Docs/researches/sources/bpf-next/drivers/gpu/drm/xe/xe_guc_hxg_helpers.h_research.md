# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_hxg_helpers.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_hxg_helpers.h`
Purpose: small helpers for the HXG message protocol used by GuC relay and similar code. Important symbols: `hxg_sizeof()` compile-time dword sizing check, type classification helpers, and reply encoders `guc_hxg_msg_encode_success/failure/busy/retry()`. Dependencies/integration: relies on `abi/guc_messages_abi.h` bitfield definitions and is used heavily by relay code to build compliant packets. Risks/study notes: `hxg_sizeof()` intentionally fails build if a structure is not u32-aligned, making it an ABI-safety helper rather than a generic size macro.
