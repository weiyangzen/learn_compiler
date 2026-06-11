# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_0_offset.h

Source group: `group-001552-a9fe1b1e3f7e`
Grouped report: `Docs/researches/groups/group-001552-a9fe1b1e3f7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_0_offset.h`
This header is the register address map for SMUIO 15.0.0, limited in this prompt to four blocks: `misc`, `reset`, `tsc`, and `swtimer`. It defines symbolic register offsets like `regSMUIO_MCM_CONFIG` and a companion `*_BASE_IDX` for each register.

Important symbols/configuration:
- `misc`: `regSMUIO_MCM_CONFIG`, `regIP_DISCOVERY_VERSION`, `regSCRATCH_REGISTER0..7`, `regIO_SMUIO_PINSTRAP`
- `reset`: `regSMUIO_GFX_MISC_CNTL`
- `tsc`: `regPWROK_REFCLK_GAP_CYCLES`, `regGOLDEN_TSC_*`, `regSOC_GOLDEN_TSC_SHADOW_*`, `regSOC_GAP_PWROK`
- `swtimer`: `regPWR_VIRT_RESET_REQ`, `regPWR_DISP_TIMER*`, and notably `regPWR_DISP_TIMER_ELAPSED_CONTROL` and `regPWR_DISP_TIMER2_ELAPSED_CONTROL`

Dependencies: by itself this file only gives register locations. Consumers need matching field-mask headers for bit definitions and whatever MMIO accessor layer the AMD driver uses. The `base address` comments show per-block decode regions; `*_BASE_IDX` looks like an addressing-domain selector used by the surrounding register access framework.

Integration role: this file anchors the numeric side of the SMUIO 15.0.0 ABI. Driver code would combine these offsets with masks from sibling headers to read identity/configuration state, scratch registers, GFX reset state, and timer/TSC state.

Risks: offsets are highly version-specific. Even within nearby versions, register inventories and numbering can drift, so sharing code across `15.0.0` and `15.0.8` without the correct header pairing is unsafe. `BASE_IDX` is easy to ignore but may be semantically important for the access path.

Study notes: compared with the 14.0.2 mask header in this work item, this file covers a much narrower subset. The two elapsed-control timer registers are new visible surface area here and are worth tracking when comparing revisions.
