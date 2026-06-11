# Research: sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.h

Source group: `group-001800-c9240ccf264a`
Grouped report: `Docs/researches/groups/group-001800-c9240ccf264a_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.h`
- Purpose: internal driver-wide declarations for RZ/G2L DU device topology and routing metadata.
- Important symbols: `enum rzg2l_du_output`, `struct rzg2l_du_output_routing`, `struct rzg2l_du_device_info`, and `struct rzg2l_du_device` with embedded DRM device, single CRTC array, and VSP array.
- Dependencies/configuration: ties together CRTC and VSP headers; hardcodes maximum counts (`1` CRTC, `1` VSP, `1` DSI) for the visible driver scope.
- Integration role: common state shared by probe, KMS, encoder, CRTC, and VSP code.
- Risks: fixed maxima mirror current SoC support; expanding hardware support would require structural changes, not just new match data.
- Study notes: routing uses “possible outputs” as a bitmask of CRTCs, not named endpoints.
