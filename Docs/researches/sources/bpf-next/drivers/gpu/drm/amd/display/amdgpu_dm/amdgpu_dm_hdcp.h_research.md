# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_hdcp.h

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_hdcp.h`
- Purpose: declares the HDCP workqueue structure and the DM-facing HDCP lifecycle APIs.
- Important symbols:
  - `struct hdcp_workqueue` holds per-link work items, connector references, `mod_hdcp` state, encryption-status tracking, content-protection persistence for MST reconnect, and SRM buffers/sysfs attribute.
  - Public APIs: `hdcp_update_display`, `hdcp_reset_display`, `hdcp_handle_cpirq`, `hdcp_destroy`, `hdcp_create_workqueue`.
- Dependencies: includes `mod_hdcp.h`, `hdcp.h`, `dc.h`, `dm_cp_psp.h`, and `amdgpu.h`.
- Integration role: shared contract between HDCP implementation and the rest of DM/CP/PSP code.
- Risks:
  - Header comments document saved MST HDCP properties, implying cross-file coupling with atomic-commit and MST get-modes paths.
  - Shared SRM buffers live in the first allocated workqueue block, so ownership/lifetime assumptions matter.
- Study notes: `AMDGPU_DM_MAX_DISPLAY_INDEX` is the key sizing dimension for per-display HDCP bookkeeping across a single link.
