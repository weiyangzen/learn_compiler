# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/session-protect.c

Source group: `group-002813-ca6dbfae8b82`
Grouped report: `Docs/researches/groups/group-002813-ca6dbfae8b82_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/session-protect.c`
- Purpose: manages firmware “session protection” reservations, mainly around association/TDLS timing windows.
- Important symbols: `iwl_mld_handle_session_prot_notif()`, `_iwl_mld_schedule_session_protection()`, synchronous wrapper `iwl_mld_start_session_protection()`, and `iwl_mld_cancel_session_protection()`.
- Dependencies/integration: uses per-vif `session_protect` state, link-to-fw-id mapping, `SESSION_PROTECTION_CMD` / `SESSION_PROTECTION_NOTIF`, and `iwl_notification_wait` to block until a start indication for a specific link arrives.
- Risks: code assumes a single active link (`WARN(hweight16(vif->active_links) > 1, ...)`); state transitions depend on notification ordering and jiffies-based derived expiry rather than authoritative FW remaining time.
- Study notes: read the notification handler first, then `_iwl_mld_schedule_session_protection()`; the rest is mainly sync/async wrappers around that state machine.
