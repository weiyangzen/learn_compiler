# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_log.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_log.h`
Purpose: public log API and compile-time log-buffer sizing policy. Important symbols/configuration: buffer sizes vary with `CONFIG_DRM_XE_DEBUG_GUC` / `CONFIG_DRM_XE_DEBUG`, total `GUC_LOG_SIZE`, region offsets, log-level conversion macros, and snapshot/print/init declarations. Dependencies/integration: couples runtime logging behavior to kernel config and GuC debug verbosity encoding. Risks/study notes: size macros are ABI-relevant because firmware writes into the layout defined here; offset math must remain aligned with GuC expectations.
