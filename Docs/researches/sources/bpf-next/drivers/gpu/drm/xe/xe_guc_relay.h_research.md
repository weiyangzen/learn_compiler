# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_relay.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_relay.h`
Purpose: public relay API for init, PF/VF send, and GuC-delivered inbound relay events. Important symbols: `xe_guc_relay_send_to_pf()`, `xe_guc_relay_process_guc2vf()`, and PF-only `send_to_vf/process_guc2pf` with `#ifdef CONFIG_PCI_IOV` stubs returning `-ENODEV`. Dependencies/integration: exposes role-specific APIs without leaking internals. Risks/study notes: build-time SR-IOV disabling converts PF APIs to stubs, so callers must tolerate feature absence.
