# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_huc.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_huc.c`
- Purpose: HuC firmware initialization, optional VRAM relocation, upload, authentication via GuC or GSC, sanitize, and info printing.
- Important symbols/configuration: `xe_huc_init()` enforces media-GT/platform rules and allocates a GSC packet BO when GSC-auth headers exist; `xe_huc_upload()` uploads firmware; `xe_huc_auth()` selects `XE_HUC_AUTH_VIA_GUC` or `XE_HUC_AUTH_VIA_GSC`; `huc_auth_via_gsccs()` builds a PXP 4.3 auth request and submits through GSC.
- Dependencies/integration: relies on generic `xe_uc_fw` state machine, MMIO auth status registers, GSC submission helpers, BO mapping, and SR-IOV/platform feature gating.
- Risks: auth path is platform-sensitive and bifurcated; GSC auth retries on pending responses and treats “already authenticated” specially; initialization deliberately disables HuC on unsupported GTs rather than hard-failing.
