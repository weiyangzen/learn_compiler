# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_log.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_log.c`
Purpose: GuC log buffer allocation, snapshot capture, human-readable dump, LFD binary export, and overflow accounting. Important symbols: chunked snapshot allocation/capture (`xe_guc_log_snapshot_alloc/capture/free`), printing (`xe_guc_log_print`, `xe_guc_log_snapshot_print`, `xe_guc_log_print_lfd`, `xe_guc_log_print_dmesg`), LFD re-encoding helpers (`xe_guc_log_add_*`, `xe_guc_log_load_lic()`), and `xe_guc_check_log_buf_overflow()`. Dependencies/integration: GuC log/LFD ABIs, force-wake and PM timestamp reads, GGTT-pinned log BOs, devcoredump-friendly ascii85 blob output, and module parameter `xe_modparam.guc_log_level`. Risks/study notes: the code assumes LIC and buffer markers are parseable from the raw log header; malformed or partially initialized firmware data is handled best-effort but could produce incomplete LFD output. Snapshotting is designed to be atomic-context-safe by chunking allocations, which is a key implementation detail.
