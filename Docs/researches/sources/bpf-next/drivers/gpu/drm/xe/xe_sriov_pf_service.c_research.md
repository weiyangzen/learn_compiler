# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_service.c

Source group: `group-001843-4c0949228340`
Grouped report: `Docs/researches/groups/group-001843-4c0949228340_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_pf_service.c`
- Purpose: PF-side VF/PF service ABI version management and per-VF handshake state.
- Important symbols/config: `xe_sriov_pf_service_init()` seeds platform `base` and common `latest` ABI versions from `guc_relay_actions_abi.h`; `pf_negotiate_version()` implements negotiation rules; `xe_sriov_pf_service_handshake_vf()` stores negotiated versions per VF; `xe_sriov_pf_service_is_negotiated()` checks feature eligibility.
- Dependencies/integration/risk/study: Integrates with PF metadata array `xe->sriov.pf.vfs[vfid].version`, logging helpers, and `drm_printer` reporting. Risk areas are the incomplete multi-major support path (`wanted_major < latest.major` currently asserts same-major and returns `-ENOPKG`) and the need to understand how GuC relay ABI constants evolve; built-in KUnit coverage is conditionally included at the end.
