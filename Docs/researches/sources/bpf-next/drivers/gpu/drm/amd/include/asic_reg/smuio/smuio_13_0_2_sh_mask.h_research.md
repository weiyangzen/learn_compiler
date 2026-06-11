# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_sh_mask.h

Source group: `group-001550-5f3c3048165c`
Grouped report: `Docs/researches/groups/group-001550-5f3c3048165c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_sh_mask.h`

This is a generated bitfield header for SMUIO IP `13.0.2`. It defines `__SHIFT` and `_MASK` macros for register fields, not register addresses. The file spans multiple hardware blocks: SMUSVI telemetry, `SMUIO_MCM_CONFIG`, two DesignWare-style I2C controllers (`CKSVII2C*`, `CKSVII2C1*`), ROM/SPI flash control (`ROM_*`, `PAGE_MIRROR_CNTL`, `CGTT_ROM_CLK_CTRL0`), GPIO/pinstrap/SMIO control, and power/timer/TSC registers under the `smuio_smuio_pwr_SmuSmuioDec` block.

Important symbols/configuration are the field macros that encode register layout contracts: e.g. `SMUIO_MCM_CONFIG__*` for package/topology identity, `CKSVII2C*_IC_CON/TAR/DATA_CMD/INTR_*` for bus mode and interrupt handling, `ROM_CNTL`/`ROM_SW_*` for BIOS ROM access, `SMU_GPIOPAD_*` for pin muxing and interrupt status/ack, and `PWR_DISP_TIMER_*`/`PWR_IH_CONTROL` for timer-driven interrupts. The `ROM_SW_DATA_1` through `ROM_SW_DATA_64` run is especially ABI-relevant because software command payload sizing depends on these fixed register names.

Dependencies are implicit: this header must be paired with a same-version offset header and register access helpers elsewhere in the AMDGPU stack. Integration-wise, it is the decode layer that lets driver code compose/extract MMIO register fields without hardcoding shifts and masks. Risks are version skew and silent misuse: many blocks are duplicated with near-identical names (`CKSVII2C` vs `CKSVII2C1`), several registers have comment-only placeholders with no field macros, and cross-version field layouts can change even when register names stay stable. Study notes: treat this as hardware specification data, not logic; the highest-value reading path is by block, especially I2C, ROM, GPIO, and power/timer groups.
