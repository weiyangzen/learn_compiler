## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`

This chunk is an auto-generated MMIO offset table for DCN 2.1.0 display hardware. It contains only `#define` constants, mapping symbolic register names to numeric offsets plus a parallel `*_BASE_IDX` selector, so higher-level display code can address ASIC blocks without hardcoding literals.

Important visible register families:
- `mmODM{3,4,5}_...`: Output Data Merger input/control registers such as data source, format, BPP, width, clock, and memory config.
- `mmOTG{0..5}_...`: large repeated timing-generator banks covering horizontal/vertical timing, blanking, sync, triggers, frame counters, CRC windows/results, stereo/3D, GSL/global sync, DRR, DSC start position, update locks, and interrupt positions.
- `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_CLOCK_CONTROL`, `mmODM_MEM_PWR_*`: OPTC-wide misc and power/clock control.
- `mmDC_PERFMON17_*`, `mmDC_PERFMON18_*`: display performance monitor counter/control blocks.
- `mmDC_I2C_*`: DDC/I2C controller, transactions, per-DDC speed/setup, EDID detect, and read-request interrupt support.
- `mmDIO_*`, `mmHPD{0..4}_*`: DIO scratch/power/clock state and HPD interrupt/control/filter registers.
- `mmDP_AUX{0..4}_*`: DP AUX software, arbitration, PHY, low-speed data, GTC sync, and wake control.
- `mmDIG{0..2}_*`: digital encoder/HDMI/audio formatter/TMDS control registers.
- `mmDP{0,1}_*`: DisplayPort main-link/video/DPHY/training/secondary-packet/MSE/DSC/ALPM registers.
- The chunk ends partway through `mmDIG2_*`, so that bank is incomplete here.

Dependencies and integration role:
- This header is data-only; it depends on external register access code to interpret these macros as MMIO offsets.
- Naming and repetition show it is meant to pair with per-register field definitions from separate headers and with generation-specific DCN display code.
- `addressBlock` and `base address` comments segment the hardware IP blocks and instance banks; the `*_BASE_IDX` values appear uniform as `2` in this chunk, suggesting a shared register aperture/indexing convention.

Risks:
- These values are ABI-like for the hardware interface; any wrong offset silently targets the wrong register.
- Repeated near-identical banks (`OTG0..5`, `DIG0..2`, `DP0..1`, `AUX0..4`) are easy to misuse via copy/paste or wrong instance selection.
- This chunk alone does not define bitfields, access width, reset values, or sequencing constraints, so it is unsafe to infer programming behavior from offsets alone.
- The file is partial here; missing earlier/later regions may contain related instances or companion blocks needed to understand full coverage.

Study notes:
- Read this as a register namespace map, not executable logic.
- The strongest pattern is instancing: once one `OTG`/`DIG`/`DP` bank is understood, later banks are mostly the same register layout at different offsets.
- For reverse-mapping driver behavior, start from high-signal registers in each family: `OTG_*_CONTROL`, `OTG_*_UPDATE_LOCK`, `DP*_DP_LINK_CNTL`, `DP*_DP_DPHY_*`, `DIG*_HDMI_CONTROL`, `DC_I2C_TRANSACTION*`, `DP_AUX*_AUX_CONTROL`.
- Keep block boundaries from the `addressBlock` comments; they are the main structural clue available in this chunk.
