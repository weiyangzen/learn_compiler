## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`

Purpose: this chunk is a register-offset catalog for DCN 3.0.0 display hardware. It contains only `#define` constants mapping symbolic register names to MMIO offsets, grouped by `addressBlock` comments. It is data/ABI-style source rather than executable logic.

Important symbols and configuration:
- `mmCM5_*` covers a large color-management block for pipe/component 5: blend gamma RAM A/B programming, HDR multiply, shaper LUT/RAM programming, 3D LUT access, coefficient format, and memory-power controls. The naming shows indexed LUT programming registers such as `*_LUT_INDEX`, `*_LUT_DATA`, `*_READ_WRITE_CONTROL`.
- `mmFMT[0-5]_*`, `mmDPG[0-5]_*`, `mmOPPBUF[0-5]_*`, `mmOPP_PIPE[0-5]_*`, `mmOPP_PIPE_CRC[0-5]_*` define repeated Output Pixel Processor-related instances: format/clamp/dither, display-pattern generator, output buffer, pipe control, and pipe CRC capture.
- `mmDSCRM[0-5]_DSCRM_DSC_FORWARD_CONFIG` exposes per-instance DSC routing/forwarding control.
- `mmODM[0-5]_*` defines Output Data Merger input/global/data-format/memory registers.
- `mmOTG[0-5]_*` is the largest repeated family: timing-generator registers for totals, blanking, sync, interrupts, stereo, snapshot, CRC windows/data, DRR, DTO, update locks, and request control.
- `mmDC_I2C_*`, `mmHPD[0-5]_*`, `mmDP_AUX[0-2]_*` cover display I/O control: I2C/DDC engines, hot-plug-detect lines, and DisplayPort AUX engines.
- `mmDC_PERFMON17/18/19/20_*` define performance-monitor blocks attached to different display subdomains.
- Nearly every symbol has a paired `*_BASE_IDX` and in this chunk they are consistently `2`, which is a configuration datum consumers likely use when indexing register-base tables.

Dependencies and integration role:
- This header is meant to be consumed by low-level AMD display driver code that performs register reads/writes; by itself it does not define bitfields or semantics.
- It likely pairs with companion headers for masks/shifts/fields for the same ASIC generation; this file only answers “where is the register,” not “how are bits laid out.”
- The `addressBlock` and `base address` comments are part of the integration contract: repeated blocks (`FMT0`..`FMT5`, `OTG0`..`OTG5`, etc.) are laid out with regular per-instance spacing, which higher-level display-pipe code can exploit when selecting a hardware instance.

Risks:
- Because this is raw macro data, any wrong offset silently misprograms hardware; review burden is high and ordinary C type checking provides no protection.
- The repeated-instance naming makes copy/paste or off-by-one mistakes easy, especially when code selects among `0`-`5` blocks.
- Offsets, `addressBlock` base comments, and `*_BASE_IDX` can be confused; consumers must know whether a macro is already a final register index or must be combined with another base.
- This chunk is partial and ends mid-`DP_AUX2` block, so any analysis of complete AUX coverage must defer to later chunks.

Study notes:
- Treat this file as an address map. Read it alongside field-definition headers and the register-access helpers in DCN code.
- The visible subsystems form a useful mental pipeline: color management (`CM5`) -> output formatting/pattern/buffer (`FMT/DPG/OPPBUF/OPP_PIPE`) -> output merge/timing (`ODM/OTG`) -> external link/control (`I2C/HPD/DP_AUX`).
- The regular instance structure is the main pattern worth memorizing; semantic meaning comes mostly from the register names, not from code in this header.
