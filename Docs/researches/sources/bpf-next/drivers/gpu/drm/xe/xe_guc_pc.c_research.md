# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pc.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_pc.c`
Purpose: host-side control plane for GuC SLPC/PC, including startup/reset, frequency bounds, power profiles, RC6-related state queries, and several platform/workaround-specific behaviors. Important symbols/configuration: H2G helpers `pc_action_reset/query_task_state/set_param/unset_param/set_strategy`, frequency encode/decode and getters/setters, fused RP value initialization, flush-frequency WA handling (`22019338487`), BMG/LNL caps, power-profile support, and lifecycle entry points `xe_guc_pc_init/start/stop/print`. Dependencies/integration: SLPC ABI, shared-data BO mapped through `xe_map_*`, MMIO registers across multiple platforms, force-wake/runtime PM, pcode tables, GT throttle/idle code, and devm/drmm cleanup. Risks/study notes: many public getters/setters return `-EAGAIN` when `freq_ready` is false during reset windows, so callers must be retry-aware. The file mixes asynchronous firmware state, direct MMIO programming, and platform-specific workarounds, making ordering around startup, flush caps, and restore paths the main area to study.
