## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`

This chunk is a pure register-offset table for AMD DCN 2.0.1 display hardware. It defines `#define` macros mapping hardware register names to MMIO offsets, plus companion `*_BASE_IDX` macros, and groups them by `addressBlock` comments such as DPP, CM, MPC/MPCC, OPP, OTG, ODM, and DC I2C. There is no executable logic here; its purpose is to give low-level display driver code stable symbolic names for programming display pipeline registers.

Important symbols in this slice are the repeated per-instance register families:
- `mmCM2_*` and `mmCM3_*`: color-management blocks for DPP instances 2 and 3, including ICSC, gamut remap, DGAM/BLNDGAM LUT programming, shaper LUTs, HDR coefficients, 3D LUT control, and memory power/status registers.
- `mmDSCL3_*`, `mmCNVC_CFG3_*`, `mmCNVC_CUR3_*`, `mmDPP_TOP3_*`: DPP3 front-end blocks for scaling, format conversion, cursor, and top-level DPP control.
- `mmMPCC0_*` through `mmMPCC4_*`, `mmMPC_*`, `mmMPCC_OGAM[0-4]_*`, `mmMPC_OUT*_*`: multi-plane composition and output-gamma programming, with per-MPCC blending state, muxing, background colors, stalls, output CSC, and OGAM LUT regions.
- `mmFMT0_*`, `mmFMT1_*`, `mmDPG0_*`, `mmDPG1_*`, `mmOPPBUF*_*`, `mmOPP_PIPE*_*`, `mmOPP_PIPE_CRC*_*`: output pixel processor formatting, test pattern generation, output buffering, and CRC capture.
- `mmODM[0-1]_*`, `mmOTG[0-1]_*`: output data merger and timing-generator programming, including totals, blank/sync windows, interrupts, CRC windows, stereo/3D, global sync, DRR, DSC start position, and update locks.
- `mmDC_I2C_*`: display I2C/DDC engine control and transaction registers.

Configuration patterns visible in the chunk:
- Naming encodes hardware block and instance number directly, for example `CM2` versus `CM3`, `MPCC0` through `MPCC4`, `OTG0` and `OTG1`.
- `addressBlock` and `base address` comments act as the structural map for generated definitions.
- `*_BASE_IDX` is uniformly `2` in this slice, which suggests the caller must combine logical offset plus a common register aperture/indexing scheme elsewhere.
- Large LUT-oriented blocks expose indexed write/data/control triplets plus many `RAMA/RAMB_*` region and slope/start/end controls, indicating piecewise-linear gamma/shaper/OGAM hardware tables rather than simple flat arrays.

Dependencies and integration role:
- This header depends only on the C preprocessor; there are no structs, enums, or helper macros visible in the chunk.
- Its real integration point is external: driver code can include this header and pair these offsets with MMIO read/write helpers and bitfield-mask headers to program the DCN display pipeline.
- The repeated block structure makes it suitable for code that abstracts over pipe/plane instances by selecting the appropriate register-name family.

Risks and maintenance concerns:
- This is data-heavy and likely generated; any mismatch with silicon documentation would silently misprogram hardware.
- Instance-number confusion is easy: `CM2`/`CM3`, `DSCL3`, `MPCCn`, `OTGn`, `FMTn`, and `OGAMn` are nearly identical structurally but distinct in offset space.
- LUT region definitions are long and repetitive, so manual edits would be error-prone; missing or shifted defines could break whole programming sequences.
- Because this is only a chunk, coverage is partial: the file clearly contains other block instances and earlier/later registers not visible here.

Study notes:
- Read this as a hardware address catalog, not as behavior.
- Start from block comments (`dpp`, `cm`, `mpc`, `opp`, `optc`, `i2c`) to map the display pipeline stages.
- When tracing a feature, look for its control/index/data trio first, then related `MEM_PWR_*`, CRC, or update-lock registers nearby.
- The strongest signal in this chunk is pipeline replication: the same functional units are instantiated per display pipe with different offset ranges.
