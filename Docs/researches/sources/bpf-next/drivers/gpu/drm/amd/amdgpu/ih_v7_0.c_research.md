# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v7_0.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v7_0.c`
- Purpose: IH 7.0 implementation, again following the same IH template but with version-specific register headers and a few v7.1 compatibility branches.
- Important symbols/config: `ih_v7_0_irq_init` special-cases `IP_VERSION(7, 1, 0)` for alternate `IH_CHICKEN` / ring1 client config register numbers and for retry-CAM enablement; `ih_v7_0_setup_retry_doorbell` programs `IH_DOORBELL_RETRY_CAM`; `sw_init` varies `ih_soft` ring size based on IP version.
- Dependencies/integration: depends on `amdgpu_ip_version`, SOC15 OSSSYS v7 headers, PSP indirect programming, NBIO doorbell/interrupt control, and standard amdgpu IH decode helpers. Exposed via `ih_v7_0_ip_block`.
- Risks: mixed support for 7.0 and 7.1 in one file increases branch complexity; retry-CAM state (`retry_cam_doorbell_index`, `retry_cam_enabled`) is only set on 7.1 and must stay aligned with surrounding IRQ code not shown here.
- Study notes: treat this as “v7 common plus 7.1 quirks”; the main new material versus v6.x is the alternate register map and retry-CAM setup, not the base ring mechanics.
