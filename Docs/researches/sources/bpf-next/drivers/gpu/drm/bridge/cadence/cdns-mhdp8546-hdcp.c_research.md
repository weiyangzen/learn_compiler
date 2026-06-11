# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-hdcp.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-hdcp.c`
- Purpose: HDCP 1.4/2.2 support layered on MHDP secure mailbox/SAPB interface.
- Important symbols/config: secure mailbox helpers mirror normal mailbox logic but use `sapb_regs`; auth flow uses `cdns_mhdp_hdcp_set_config()`, `_auth_14()`, `_auth_22()`, periodic link checking via delayed work, and connector property updates via `prop_work`.
- Dependencies/integration: relies on core mailbox event wait (`cdns_mhdp_wait_for_sw_event()`), DRM HDCP property semantics, and `mhdp->connector` being valid during property updates/checks.
- Risks/study notes: authentication paths use negative/`-1` style failures inconsistently; several operations ignore return values from intermediate mailbox helpers; recovery logic re-authenticates asynchronously, so state-debugging should inspect both `hdcp.value` and pending work.
