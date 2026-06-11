# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_8_offset.h

Source group: `group-001552-a9fe1b1e3f7e`
Grouped report: `Docs/researches/groups/group-001552-a9fe1b1e3f7e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_8_offset.h`
This header is a broader SMUIO 15.0.8 register map. It covers `tsc`, `swtimer`, `misc`, `i2c`, `rom`, and `gpio`, making it much closer in surface area to the 14.0.2 mask header than the narrower 15.0.0 offset file.

Important symbols/configuration:
- `tsc` and `swtimer` keep the expected `regPWROK_REFCLK_GAP_CYCLES`, `regGOLDEN_TSC_*`, `regSOC_*`, `regPWR_DISP_TIMER*`, and `regPWR_IH_CONTROL`
- `misc` exposes `regSMUIO_MCM_CONFIG`, `regIP_DISCOVERY_VERSION`, and `regSCRATCH_REGISTER0..7`; scratch offsets have moved relative to 15.0.0
- `i2c` defines full register maps for both `CKSVII2C` and `CKSVII2C1`, including control, timing, interrupt, DMA, abort-source, enable/status, and component-identification registers, plus `regSMUIO_PWRMGT`
- `rom` exposes the complete flash/ROM window from `regROM_CNTL` through `regROM_SW_DATA_64`
- `gpio` includes pad configuration, strap, interrupt, MP interrupt status, and SMIO control registers

Dependencies: this file provides addresses only. Consumers need matching field definitions and the AMD register access infrastructure. The `base address` comments and `*_BASE_IDX` macros indicate the mapping domain for each block.

Integration role: it is the address inventory needed for low-level SMUIO features in the driver: firmware/strap inspection, GPIO control, I2C transactions, ROM reads/writes, and timer/TSC management. Because it covers two full I2C controllers and the ROM/GPIO blocks, it is a major hardware-description header rather than a small feature-specific table.

Risks: heavy version sensitivity and high blast radius. A wrong offset here would redirect MMIO to unrelated hardware state. The shift from 15.0.0 scratch register numbering and the absence of the 15.0.0 `reset` block in this prompt are reminders that even nearby revisions can differ materially.

Study notes: the file is easiest to digest block-by-block. The I2C regions are almost perfectly duplicated with `CKSVII2C1_*` starting later in the address space. The ROM block shows a dense sequential data window, and the GPIO block is similarly sequential, which suggests generated register ranges rather than hand-curated definitions.
