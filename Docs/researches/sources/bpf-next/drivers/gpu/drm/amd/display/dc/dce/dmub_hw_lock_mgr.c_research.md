# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_hw_lock_mgr.c

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dmub_hw_lock_mgr.c`
Purpose: centralizes DMUB hardware-lock command emission and policy decisions for when locks are required by PSR/Replay-like embedded-panel features. Important symbols are `dmub_hw_lock_mgr_cmd`, `dmub_hw_lock_mgr_inbox0_cmd`, `dmub_hw_lock_mgr_does_link_require_lock`, `dmub_hw_lock_mgr_does_context_require_lock`, `should_use_dmub_inbox1_lock`, and `should_use_dmub_inbox0_lock_for_link`. Dependencies are the DMUB service helpers, `dc`/`dc_link` feature flags (`psr_settings`, `replay_settings`), and DMUB metadata bits advertising inbox0 lock support. Integration role: decision and transport layer for two different lock mechanisms: full DMUB command path and inbox0 interlock path. Risks/study notes: lock policy is explicitly version- and feature-sensitive (`dce_version >= DCN_VERSION_4_01` disables inbox1 path); context-wide evaluation walks `context->streams` directly, so null/partial state handling matters; and the “requires lock” heuristic is narrow and tied to embedded-panel power features only.
