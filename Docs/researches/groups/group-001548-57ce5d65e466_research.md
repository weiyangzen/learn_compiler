## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_8_0_sh_mask.h`
Purpose: auto-generated SMU 8.0 register field dictionary. It defines `__MASK` and `__SHIFT` macros for packing/unpacking MMIO register bitfields, with no executable logic.

Important symbols/configuration: the file is organized by hardware block prefix. `THM_*` and `TMON*` cover thermal control, trip points, interrupts, remote/local sensor data, calibration coefficients, and fuse-programmed limits. `MP0*`, `SMU_MP1_*`, `SAM_*`, `MP_DRAM_CNTL_*`, `MP_IOC_*`, and `MP_INTERRUPT_*` cover MP0/MP1 messaging, indirect access, DRAM request formatting, IOC state, and interrupt control. `CURRENT_*`, `UNBPM_*`, `SPR_*`, `SPMI_*`, `GENERAL_PWRMGT`, `*_DEEP_SLEEP_*`, `CG_FREQ_TRAN_VOTING_*`, `VDDGFX_*`, `LCAC_*`, and `GC_CAC_*` expose CPU/NB/GFX power-management, voltage, clock gating, deep sleep, and current-activity counters. Many fields are split across numbered fuse/data registers, so some logical values span multiple macros/registers.

Dependencies and integration role: this header is only meaningful with matching register offset headers and low-level AMD register access code that reads/writes raw 32-bit registers. It is effectively ABI surface for the driver’s contract with SMU/thermal/power hardware and firmware-facing mailboxes.

Risks: heavy generation makes it easy to use the wrong ASIC-family header; there is no type safety or validation; reserved fields are pervasive and writing them incorrectly can be hardware-sensitive; many names differ only by index/suffix (`TMON0` vs `TMON1`, `*_0`..`*_15`, `CG_FREQ_TRAN_VOTING_0`..`7`), which raises copy/paste risk. Study by prefix and by repeated `MASK`/`SHIFT` idiom rather than linearly.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_offset.h`
Purpose: SMUIO 10.0.2 register offset map. It assigns `mm...` register offsets plus `BASE_IDX` selectors for several SMUIO address blocks.

Important symbols/configuration: visible blocks are `smuio_misc` (`mmSMUIO_MCM_CONFIG`, `mmIP_DISCOVERY_VERSION`, scratch registers, pinstrap), `smuio_reset` (`mmSMUIO_MP_RESET_INTR`, `mmSMUIO_SOC_HALT`, `mmSMUIO_GFX_MISC_CNTL`), `smuio_ccxctrl` (golden TSC and PWROK timing registers), `smuio_swtimer` (virtual reset, display timer, IH control), and `smuio_svi0` (telemetry/current VID). The `base address` comments matter because identical small offsets live under different decode blocks.

Dependencies and integration role: meant to pair with a matching shift/mask header so driver code can locate a register here, then apply field masks there. `BASE_IDX` values indicate different register aperture/index spaces and are part of the calling convention for the register access helpers.

Risks: the include guard is incomplete here: `#ifndef _smuio_10_0_2_OFFSET_HEADER` is present but there is no corresponding `#define`, so repeated inclusion is not actually blocked. Also, mixing up base-address comments or `BASE_IDX` values would silently target the wrong register block.

Study notes: treat this as an address catalog, not semantics. Read it alongside the 10.0.2 `sh_mask` file to map offsets to field layout.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_sh_mask.h`
Purpose: SMUIO 10.0.2 bitfield layout header. It supplies `__SHIFT` and `__MASK` macros for the offsets defined in the companion 10.0.2 offset header.

Important symbols/configuration: `SMUIO_MCM_CONFIG` describes die/package/socket identity bits; `IP_DISCOVERY_VERSION` and `IO_SMUIO_PINSTRAP` expose discovery/pinstrap state; `SCRATCH_REGISTER0`..`7` are full-width scratchpads. Reset/power fields include `SMUIO_MP_RESET_INTR`, `SMUIO_SOC_HALT`, and `SMUIO_GFX_MISC_CNTL`. CCX/power timing fields cover PWROK gap cycles and 64-bit golden TSC values split into upper/lower registers. `PWR_VIRT_RESET_REQ`, display timer control/global control, and `PWR_IH_CONTROL` define timer/interrupt behavior. `SMUSVI0_TEL_PLANE0` and `SMUSVI0_PLANE0_CURRENTVID` expose SVI telemetry and VID state.

Dependencies and integration role: designed to be consumed with `smuio_10_0_2_offset.h`; offset macros locate registers, these macros describe field extraction/insertion. Together they form a generated hardware interface layer for SMUIO register programming.

Risks: same incomplete include-guard pattern as the offset header, so multiple inclusion is not protected. Field widths are sometimes narrow inside 32-bit registers (`0x00FFFFFFL`, `0x01FFFFFFL`, top-byte VID fields), so incorrect sign/width assumptions in callers are easy mistakes. Timer control registers also have adjacent enable/disable/mask/ack bits that should be handled carefully.

Study notes: this file is much smaller than the SMU 8.0 mask header, so it is a good entry point for understanding AMD’s generated register-header conventions: register comment, then paired shift/mask macros, usually one per field.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_offset.h`
Purpose: SMUIO 11.0.0 register offset map for a newer generation, with a much broader surface than 10.0.2.

Important symbols/configuration: the main `smuio_smuio_SmuSmuioDec` block includes `mmSMUSVI0_TEL_PLANE0`, `mmSMUIO_MCM_CONFIG`, two large `CKSVII2C` controller register banks (`CKSVII2C_*` and `CKSVII2C1_*`), reset/power registers, a large ROM control/data window (`mmROM_*`, `mmROM_SW_DATA_1`..`64`), GPIO/pinstrap/SMIO interrupt and pad-control registers, and PCC/GPIO select registers. A second `smuio_pwr` block at base `0x5a800` repeats power-oriented registers like `IP_DISCOVERY_VERSION`, PWROK/TSC state, scratch registers, and display/IH timer control with `BASE_IDX 1`.

Dependencies and integration role: this is the address side of the SMUIO 11.0.0 hardware interface and would normally be paired with a same-version mask header plus register access helpers. The duplicated names across decode blocks make the `BASE_IDX` part of the effective register identity.

Risks: same symbolic register names appear in different blocks (`mmIP_DISCOVERY_VERSION`, scratch registers, timer controls), so callers must respect both block context and `BASE_IDX`. The header is large and index-heavy, especially the two I2C banks and 64-word ROM software data aperture, which makes off-by-one and wrong-bank mistakes plausible.

Study notes: compared with 10.0.2, this version adds substantial I2C, ROM, and GPIO/SMIO plumbing. Study it by functional cluster: I2C, ROM, GPIO/pad/interrupt, then the separate power decode block.
