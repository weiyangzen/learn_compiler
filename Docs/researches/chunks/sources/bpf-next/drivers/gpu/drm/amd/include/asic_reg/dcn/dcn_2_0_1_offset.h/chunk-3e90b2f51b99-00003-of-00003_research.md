## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`

This chunk is a generated register-offset header for AMD DCN 2.0.1 display hardware. It defines symbolic MMIO/indexed register addresses as preprocessor macros, grouped by hardware block via `// addressBlock:` comments. The file is data-only: no functions, structs, or logic, but it is still ABI-critical because display, AUX/I2C, HPD, HDMI/DP, GPIO, and Azalia audio code will compile these constants directly into register access paths.

Important visible symbol families:
- `mmDC_I2C_*`: DDC/I2C transaction and EDID-detect register offsets.
- `mmDIO_*`, `mmDIG_SOFT_RESET`: display I/O scratch, memory-power, clock, interrupt, and reset control.
- `mmHPD0_*`, `mmHPD1_*`: hot-plug-detect status/control blocks.
- `mmDP_AUX0_*`, `mmDP_AUX1_*`: DisplayPort AUX engine control/status/data and DPHY tuning/status.
- `mmDIG0_*`, `mmDIG1_*`: digital encoder/HDMI/audio formatter/TMDS controls, with large repeated per-instance register sets.
- `mmDP0_*`, `mmDP1_*`: DisplayPort link, MSA, DPHY, secondary packet, MSE, DSC, and metadata transmission registers.
- `mmDCIO_*`, `mmUNIPHY*`, `mmDC_GPIO_*`, `mmPHY_AUX_CNTL`, `mmAUXI2C_PAD_ALL_PWR_OK`: chip-level display I/O, GPIO, PHY, and pad control.
- `ixAZF0ENDPOINT*` and `ixAZF0INPUTENDPOINT*`: indexed Azalia/HDMI audio codec endpoint and input-endpoint registers, distinct from `mm*` MMIO naming.

Configuration/pattern notes visible in the chunk:
- Nearly every MMIO macro has a paired `*_BASE_IDX` macro, and in this chunk they are consistently `2`.
- Address block comments expose per-instance spacing, e.g. `hpd1` base `0x20`, `dp_aux1` base `0x70`, `dig1`/`dp1` base `0x400`, showing how replicated hardware instances are laid out.
- Naming is highly regular: same functional register families are cloned across lane/engine instances (`DIG0` vs `DIG1`, `DP0` vs `DP1`, `AUX0` vs `AUX1`).

Dependencies and integration role:
- Intended for inclusion by low-level AMDGPU/DC display code that performs register reads/writes against DCN 2.0.1 hardware.
- It likely works alongside separate mask/shift headers and register access helpers; this file supplies only offsets/indices, not bitfield definitions.
- The `ix*` endpoint definitions are for indexed codec programming paths, so audio/display integration code depends on both `mm*` and `ix*` namespaces.

Risks:
- No type safety or namespace isolation beyond naming conventions; using `DIG1` offsets in `DIG0` code is an easy copy/paste failure mode.
- The file is repetitive and machine-generated in style, so manual edits are risky and hard to review.
- Comments are the only structural grouping; consumers must already know which access path uses `mm*` direct offsets versus `ix*` indexed registers.
- Because this is only a partial chunk, block coverage is incomplete; earlier/later definitions may provide related instances or shared register families not visible here.

Study notes:
- Read this as a hardware map, not logic. Start from block comments, then track repeated register families across instances to understand engine replication.
- `DIG*` covers HDMI/TMDS/audio formatter controls; `DP*` covers DisplayPort transport/link training; `DP_AUX*` covers AUX channel transactions; `HPD*` covers cable events.
- The Azalia endpoint tables suggest HDMI/DP audio codec exposure is tightly integrated into the display engine register model.
