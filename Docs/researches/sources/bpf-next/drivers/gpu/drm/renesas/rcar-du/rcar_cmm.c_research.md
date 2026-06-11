# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.c`
- Purpose: standalone driver for the R-Car Color Management Module, currently focused on 1D LUT programming and runtime power control.
- Important symbols/configuration: `struct rcar_cmm` stores MMIO base and LUT-enabled state; `rcar_cmm_setup()` enables/disables LUT and writes 256 RGB entries via `drm_color_lut_extract`; runtime PM wrappers `rcar_cmm_enable()`/`disable()` gate access.
- Dependencies/integration: exported symbols are consumed by the DU CRTC code; platform binding via `renesas,rcar-gen[23]-cmm`; runtime PM ensures the DU can sequence CMM around display enable/disable.
- Risks: TODO notes lack of LUT double-buffering, so updates may race active scanout; `rcar_cmm_disable()` blindly resets LUT state on powerdown, requiring the DU to replay configuration after every enable.
- Study notes: this is intentionally narrow. The integration contract is “enable device, then call setup, then disable when channel stops.”
