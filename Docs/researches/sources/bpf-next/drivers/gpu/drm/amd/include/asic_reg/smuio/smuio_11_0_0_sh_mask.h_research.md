# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_sh_mask.h

Source group: `group-001549-3efc62ff02fb`
Grouped report: `Docs/researches/groups/group-001549-3efc62ff02fb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_sh_mask.h`
- Purpose: versioned SMUIO bitfield-definition header for SMU/I/O MMIO registers. It provides `__SHIFT` and `__MASK` macros, not register addresses.
- Important symbols/configuration: broad coverage across two address blocks. Main clusters are SVI telemetry (`SMUSVI0_TEL_PLANE0`), package topology (`SMUIO_MCM_CONFIG`), two I2C controller register sets (`CKSVII2C_*` and `CKSVII2C1_*`), ROM control/data (`ROM_*`, `ROM_SW_*`), GPIO/pinstrap/interrupt control (`SMU_GPIOPAD_*`, `ROM_CC_BIF_PINSTRAP`, `IO_SMUIO_PINSTRAP`, `SMUIO_GPIO_INT*`), SMIO routing, and power-side timing/scratch/TSC registers (`PWR_*`, `GOLDEN_TSC_*`, `SCRATCH_REGISTER*`).
- Dependencies: meant to pair with matching offset headers for the same IP version so code can combine register address + mask/shift. The separation is explicit in the file: field macros only, no offsets.
- Integration role: this is ABI-like hardware metadata for low-level register packing/unpacking. The duplicated `CKSVII2C_*` / `CKSVII2C1_*` blocks show support for two near-identical I2C instances, while the `smuio_smuio_pwr_SmuSmuioDec` section maps the power-management-side register fields.
- Risks: highly version-sensitive; using these masks with a different `smuio_*` generation can silently corrupt MMIO operations. There is also an apparent naming typo: `CKSVII2C_IC__RAW_INTR_STAT__R_TX_EMPTY__SHIFT` has an extra `__` segment and does not match sibling macro naming. Some commented registers have no field macros at all, so consumers may need raw register access.
- Study notes: treat this as generated silicon-description data. The large `ROM_SW_DATA_1`..`ROM_SW_DATA_64` run indicates bulk firmware/ROM payload staging. GPIO interrupt acks and pinstraps are bit-per-pin layouts, so off-by-one mistakes are an obvious review target.
