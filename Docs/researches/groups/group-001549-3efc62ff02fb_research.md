## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_sh_mask.h`
- Purpose: versioned SMUIO bitfield-definition header for SMU/I/O MMIO registers. It provides `__SHIFT` and `__MASK` macros, not register addresses.
- Important symbols/configuration: broad coverage across two address blocks. Main clusters are SVI telemetry (`SMUSVI0_TEL_PLANE0`), package topology (`SMUIO_MCM_CONFIG`), two I2C controller register sets (`CKSVII2C_*` and `CKSVII2C1_*`), ROM control/data (`ROM_*`, `ROM_SW_*`), GPIO/pinstrap/interrupt control (`SMU_GPIOPAD_*`, `ROM_CC_BIF_PINSTRAP`, `IO_SMUIO_PINSTRAP`, `SMUIO_GPIO_INT*`), SMIO routing, and power-side timing/scratch/TSC registers (`PWR_*`, `GOLDEN_TSC_*`, `SCRATCH_REGISTER*`).
- Dependencies: meant to pair with matching offset headers for the same IP version so code can combine register address + mask/shift. The separation is explicit in the file: field macros only, no offsets.
- Integration role: this is ABI-like hardware metadata for low-level register packing/unpacking. The duplicated `CKSVII2C_*` / `CKSVII2C1_*` blocks show support for two near-identical I2C instances, while the `smuio_smuio_pwr_SmuSmuioDec` section maps the power-management-side register fields.
- Risks: highly version-sensitive; using these masks with a different `smuio_*` generation can silently corrupt MMIO operations. There is also an apparent naming typo: `CKSVII2C_IC__RAW_INTR_STAT__R_TX_EMPTY__SHIFT` has an extra `__` segment and does not match sibling macro naming. Some commented registers have no field macros at all, so consumers may need raw register access.
- Study notes: treat this as generated silicon-description data. The large `ROM_SW_DATA_1`..`ROM_SW_DATA_64` run indicates bulk firmware/ROM payload staging. GPIO interrupt acks and pinstraps are bit-per-pin layouts, so off-by-one mistakes are an obvious review target.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_offset.h`
- Purpose: minimal register-offset header for SMUIO 11.0.6.
- Important symbols/configuration: only three offsets are exposed under base address `0x5a000`: `mmCGTT_ROM_CLK_CTRL0` (`0x00e4`), `mmROM_INDEX` (`0x00e5`), and `mmROM_DATA` (`0x00e6`), all with `BASE_IDX 0`.
- Dependencies: intended to be used with a matching 11.0.6 mask header; the naming convention (`mm*`) differs from later `reg*` headers.
- Integration role: this subset is enough for ROM clock gating and indexed ROM read/write access, suggesting the visible consumer scope is limited to ROM interaction rather than full SMUIO programming.
- Risks: the header is intentionally sparse. Code assuming a complete SMUIO map would fail at compile time or fall back to wrong versioned constants. The `BASE_IDX` value is part of the addressing contract and must not be mixed with headers using another index space.
- Study notes: compare with 13.0.2 to see the same ROM region expanded into a much larger block; 11.0.6 here is a narrow cutout, not a full IP description.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_sh_mask.h`
- Purpose: companion bitfield header for the tiny 11.0.6 ROM-related offset set.
- Important symbols/configuration: defines fields for `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, and `ROM_DATA`. `CGTT_ROM_CLK_CTRL0` exposes clock-gating timing and override bits; `ROM_DATA` is full-width `0xFFFFFFFF`. `ROM_INDEX` uses a `0x01FFFFFF` mask, which is a 25-bit index field.
- Dependencies: paired with `smuio_11_0_6_offset.h`; without offsets, these masks are not actionable.
- Integration role: provides the bit-level contract for ROM indexed access and ROM clock control on SMUIO 11.0.6.
- Risks: the `ROM_INDEX` field width differs from the 11.0.0 mask header’s `0x00FFFFFF` ROM index definition, so cross-version reuse is unsafe even for apparently similar register names.
- Study notes: this file is a good example of how the generated headers separate “where the register lives” from “how its fields are packed.”

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_offset.h`
- Purpose: small SMUIO 12.0.0 offset header for two GFX/power-status registers.
- Important symbols/configuration: `mmSMUIO_GFX_MISC_CNTL` at `0x00c8` with `BASE_IDX 0`, and `mmPWR_MISC_CNTL_STATUS` at `0x0183` with `BASE_IDX 1`.
- Dependencies: requires a matching mask header for field decoding; the split base indices imply two different register apertures or blocks.
- Integration role: exposes just enough addressing to query or control GFXOFF/power-state related status, not the full SMUIO block.
- Risks: the mixed `BASE_IDX` values are easy to mishandle. A caller that treats both registers as belonging to the same block would read the wrong hardware location.
- Study notes: this header is much more focused than the 11.x/13.x SMUIO maps; it is effectively a narrow status/control slice.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_sh_mask.h`
- Purpose: field definitions for the two SMUIO 12.0.0 power/GFX status registers.
- Important symbols/configuration: `SMUIO_GFX_MISC_CNTL__PWR_GFXOFF_STATUS` and `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS` both use mask `0x00000006` at shift `1`; `PWR_MISC_CNTL_STATUS` also has `PWR_GFX_RLC_CGPG_EN` at bit 0.
- Dependencies: paired with `smuio_12_0_0_offset.h`.
- Integration role: lets code decode whether graphics-off is active and whether RLC CGPG is enabled, from two related but distinct registers.
- Risks: identical `PWR_GFXOFF_STATUS` encoding appears in two different registers, which is convenient but can hide semantic differences if callers treat them as interchangeable. Only visible fields are defined; consumers must not assume the rest of the register layout.
- Study notes: this header is unusually compact and useful for understanding the naming convention: subsystem prefix, register name, then field name with `__SHIFT`/`__MASK`.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_2_offset.h`
- Purpose: large SMUIO 13.0.2 register map defining offsets for both the main SMUIO block and the power-side SMUIO block.
- Important symbols/configuration: main block at base `0x5a000`, power block at base `0x5a800`. The main block includes full I2C0/I2C1 register banks, ROM control/data windows, GPIO pad control, pinstraps, PCC/GPIO interrupt selection, SMIO routing, and GFX misc control. The power block includes discovery/versioning, PWROK gap control, TSC increment/count/shadow registers, scratch registers, and display-timer/interrupt-handling control.
- Dependencies: meant to pair with a corresponding 13.0.2 mask header; this file only gives addresses and `BASE_IDX` values. Naming uses `reg*` rather than `mm*`.
- Integration role: this is the full address inventory a driver would need to program SMUIO features for this IP revision. The contiguous register runs make it suitable for generic register-access helpers and for keeping hardware programming tables versioned by ASIC generation.
- Risks: because many names are repeated across generations, the main risk is silent address drift when mixing this header with masks from another version. The file also mixes `BASE_IDX 0` and `BASE_IDX 1` by address block, so accessors must preserve block identity. Large contiguous ROM and GPIO regions invite off-by-one mistakes during table-driven code generation.
- Study notes: this header shows the structural correspondence to the 11.0.0 mask file very clearly: almost every register family named in that mask header appears here as an offset. It is useful as the “where” half of the SMUIO hardware description.
