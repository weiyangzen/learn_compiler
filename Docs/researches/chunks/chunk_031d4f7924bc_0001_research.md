# Chunk Research: chunk_031d4f7924bc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 1-2384

## Scope and Role

This chunk is the opening slice of a generated AMDGPU DPCS 4.2.0 register shift/mask header. It contains no executable C logic; its public API is a large set of preprocessor constants that describe bit positions and masks for hardware registers. The file-level purpose is to pair with the corresponding offset header so display code can address a register and then isolate or compose individual fields.

The visible range includes the license, include guard `_dpcs_4_2_0_SH_MASK_HEADER`, CR proxy register fields for `DPCSSYS_CR0` through `DPCSSYS_CR4`, two power-sequencer blocks `PWRSEQ0` and `PWRSEQ1`, complete `RDPCSTX0`, `RDPCSTX1`, and `RDPCSTX2` transmitter mask families, and the first part of `RDPCSTX3` through `RDPCSTX3_RDPCSTX_SPARE`. The range ends before `RDPCSTX3_RDPCSTX_CNTL2`, which begins at line 2385.

## Visible APIs

- Lines 21-22 define the include guard used to prevent duplicate macro definitions when the header is included by ASIC resource code.
- Lines 25-67 define `DPCSSYS_CR{0..4}_DPCSSYS_CR_ADDR` and `DPCSSYS_CR{0..4}_DPCSSYS_CR_DATA` field macros. Each CR address/data register exposes a 16-bit field at shift `0x0` with mask `0x0000FFFFL`.
- Lines 70-235 define `PWRSEQ0_*` macros for GPIO power-sequence enable/control/mask/readback, panel power-sequence control/state/delays/reference dividers, backlight PWM control/period/update-lock fields, and a full-width spare register.
- Lines 240-405 repeat the same power-sequencer API shape for `PWRSEQ1_*`.
- Lines 410-1020 define a complete `RDPCSTX0_*` transmitter block. Field groups cover transmitter reset/FIFO/lane controls, clock gating/status, interrupt status/clear/mask bits, PLL update data and override registers, CR address/data access, SRAM power control, scratch/spare fields, CR conversion FIFO status, DMCU DP-alt blocking, PHY control registers `PHY_CNTL0` through `PHY_CNTL17`, PHY fuse fields, PHY RX load values, lane byte-order control, and PLL update address/data override masks.
- Lines 1023-1633 repeat the complete transmitter mask family for `RDPCSTX1_*`.
- Lines 1636-2246 repeat the complete transmitter mask family for `RDPCSTX2_*`.
- Lines 2249-2384 start `RDPCSTX3_*` and include `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `RDPCSTX_INTERRUPT_CONTROL`, `RDPCS_TX_PLL_UPDATE_DATA`, `RDPCS_TX_CR_ADDR`, `RDPCS_TX_CR_DATA`, `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_SCRATCH`, and `RDPCSTX_SPARE`.

## Register Field Structure

The API pattern is consistently `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Consumers are expected to combine these constants with register-read/write helper macros to extract and insert hardware bitfields. Several groups have intentional repetitive lane packing:

- Power-sequencer GPIO fields are arranged in byte-like clusters for `VARY_BL`, `DIGON`, and `BLON`.
- Panel sequencing exposes enable, target state, sync, digital-on, backlight-on, polarity, override, state, done, delay, and reference-divider fields.
- Backlight PWM exposes active count, fractional enable, enable, frame-start update recognition, post-frame-start delay, group register lock/update-pending/readback, and override fields.
- Transmitter control fields cover soft resets, FIFO enable/start, per-lane FIFO enables, lane bit/byte ordering, CR register block enable, non-DP-alt block enable, DP-alt status, and PHY encoding selection.
- PHY fields are per-lane where applicable: TX reset/disable/clock-ready/data-enable/request/ack, termination, invert, equalization bypass, high-protection enable, low-power detect, rate, width, detect-receiver request/result, P-state, MPLL enable, generic input/output buses, and equalization fuse values.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control flow is the include guard:

1. If `_dpcs_4_2_0_SH_MASK_HEADER` is not already defined, the macro body is made visible.
2. Including translation units can then use the global macro constants directly.
3. Register access control flow lives in consumer code, typically by pairing `reg...` address macros from `dpcs_4_2_0_offset.h` with these `*_SHIFT` and `*_MASK` definitions through AMD display register helper macros.

Because this is generated hardware description data, ordering mostly follows the hardware address-block/register order and the offset header. The repeated `RDPCSTX{0,1,2}` blocks are structurally parallel, which lets consumer code or generated tables map instances by prefix.

## State and Invariants

- The header encodes hardware register layout, not software-owned state. The constants become part of the compile-time ABI between AMD display code and the DPCS register map for this ASIC generation.
- Most visible masks are 32-bit register masks with an `L` suffix. Full-register scratch/spare and PLL update data override fields use `0xFFFFFFFFL`; high-bit fields such as enable/reset/status bits use masks like `0x80000000L`.
- CR address/data fields are fixed 16-bit proxy fields across CR0-CR4.
- `PWRSEQ0` and `PWRSEQ1` have matching field layouts but different register instances.
- `RDPCSTX0`, `RDPCSTX1`, and `RDPCSTX2` have matching field layouts in this chunk. `RDPCSTX3` is only partially visible, so its full-layout equivalence must be confirmed from the next chunk.
- Some names intentionally contain doubled suffix words, such as `..._MASK_MASK`, because the hardware field itself is named `*_MASK` and the generated macro adds the `_MASK` suffix.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, alongside `dpcs_4_2_0_offset.h`. The offset header supplies register addresses and base indices; this header supplies field shifts and masks.
- The constants are intended for AMD display register helper infrastructure, visible near the include site via `reg_helper.h`, and for DCN 3.1 resource configuration code.
- The same directory contains related DPCS versions such as `dpcs_4_2_2_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`; many field layouts are closely related but should not be assumed identical without checking the ASIC-specific header.
- There are no local function, type, struct, enum, or inline dependencies inside this chunk. Dependencies are macro-name contracts with downstream C code and generated offset headers.

## Risks and Invariants to Preserve

- Any shift or mask change can cause register writes to affect the wrong hardware bits. This is especially risky for reset, clock, power, PLL, interrupt-clear, and DP-alt access-control fields.
- Instance prefixes matter. Accidentally using `RDPCSTX0_*` masks with a different transmitter's address macros may compile but can make code harder to audit and may hide generation mismatches.
- The repeated transmitter blocks make copy/paste or generation drift hard to spot manually. Cross-version comparisons show that older DPCS headers can place semantically similar fields at different bit positions, so code must include the correct ASIC version.
- Full-width `0xFFFFFFFFL` and high-bit `0x80000000L` masks should be handled through unsigned/register helper paths. Ad hoc signed arithmetic around these macros could create portability or warning issues.
- Do not normalize away doubled generated names such as `RDPCS_REG_FIFO_ERROR_MASK_MASK`; those are part of the field API consumed by generated or table-driven code.
- The chunk boundary occurs inside the `RDPCSTX3` address block. Treating this report as a complete `RDPCSTX3` summary would omit later control and PHY macros.

## Unresolved Cross-Chunk References

- Line 2385 starts `RDPCSTX3_RDPCSTX_CNTL2`, followed by DMCU DP-alt, PHY control, fuse, RX load, byte-order, and PLL override fields that mirror earlier transmitter instances. Those fields are outside this chunk.
- Later chunks likely continue additional `RDPCSTX` instances and other DPCS address blocks. Full-file conclusions require merging all chunk reports for the 103385-line header.
- This chunk does not show the matching register addresses for these fields; those are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`.
- This chunk does not show the register helper macros or call sites that decide read/modify/write sequencing, locking, polling, or interrupt handling semantics. Those must be resolved from AMD display resource and register access code.
