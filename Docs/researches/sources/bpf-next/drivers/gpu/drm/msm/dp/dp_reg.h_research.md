# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_reg.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_reg.h`
- Purpose: register and bitfield catalog for the MSM DP block, including TX core, HPD, AUX, link, audio, SDP, PSR, test-pattern, and some HDCP-related addresses.
- Important symbols/configuration: defines hardware-version constants, interrupt/status bits, HPD masks, link-control/configuration fields, VSC/SDP registers, interface timing registers, PSR controls, and flush-mode helpers using `FIELD_PREP`.
- Dependencies/integration: consumed across DP aux/link/panel/display/ctrl code for MMIO programming and status decoding.
- Risks: this header is effectively the hardware ABI; incorrect offsets or reused masks would silently corrupt register programming. A few sections mix generations and functional blocks, so call sites must know which base region they are programming.
- Study notes: keep this open when reading `dp_panel.c` and the unseen controller code; it explains why link and interface blocks are separately ioremapped in `dp_display.c`.
