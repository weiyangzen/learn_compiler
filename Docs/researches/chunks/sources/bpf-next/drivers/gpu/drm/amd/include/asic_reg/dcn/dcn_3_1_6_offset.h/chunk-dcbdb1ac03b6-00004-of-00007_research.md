## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`

This chunk is a C preprocessor register-offset map for AMD DCN 3.1.6 display hardware. It contains only `#define` constants: each `reg...` symbol maps a hardware register name to a numeric offset, and each paired `..._BASE_IDX` maps that register to a base-address index, mostly `2` or `3`.

Important visible register groups:

- `MPC_OUT2/3_CSC_*`: output color-space-conversion mode and matrix coefficient registers.
- `MPC_RMU*`: RMU control, shaper LUT programming, RAM A/B region controls, 3D LUT data/index/control, normalization, and output offsets.
- `ABM0` through `ABM3`: ambient/backlight management PWM levels, ACE controls, luma statistics, histogram bins/results, and master lock registers.
- `DPG`, `FMT`, `OPPBUF`, `OPP_PIPE`, `OPP_PIPE_CRC`: per-output-pipe display pattern generation, formatting/dither/clamp, output pipe buffering, pipe control, and CRC capture.
- `DSCRM*`, `OPP_TOP`, `DC_PERFMON16`: DSC forwarding, OPP top-level controls, and performance counter registers.
- `ODM0` through `ODM3`: OPTC input/global/data-format/width/clock/memory configuration.
- `OTG0` through `OTG3`: timing generator totals, blank/sync controls, status counters, update locks, interrupts, CRC windows/results, global sync, DRR, DSC start, and spare registers.
- `HPD0` through `HPD4`: hotplug-detect status/control/filter registers.
- `DP0` and partial `DP1`: DisplayPort link, stream, DPHY, secondary-data, MSE/MSO/DSC/metadata/ALPM/GSP registers.
- `DIG0`: digital frontend/backend, HDMI metadata/audio/infoframe/generic packet, ACR, TMDS, version, and disable controls.

There are no functions, structs, includes, or runtime logic in the visible chunk. Its dependency surface is the C preprocessor and the AMD display driver code that includes this header to perform MMIO register access. The paired `regFOO` and `regFOO_BASE_IDX` naming convention is the key integration contract.

Risks are mainly hardware-ABI risks: wrong offsets or base indices can program the wrong MMIO register. The file appears generated or table-derived; manual edits are risky. Repeated instance blocks have regular offset patterns but also intentional gaps, so consumers should not derive missing addresses arithmetically unless another source explicitly allows it. This chunk is partial: it begins mid-definition area and ends inside the `DP1` block, so file guards, provenance comments, and later register blocks are not visible here.

Study notes: read this as a hardware register namespace, not application logic. The address-block comments are useful landmarks for display pipeline stages: MPC/RMU color processing, OPP output formatting, OPTC/OTG timing, DIO HPD/DP/DIG link output. The `BASE_IDX` split is as important as the numeric offset because register access helpers typically need both pieces to reach the correct hardware aperture.
